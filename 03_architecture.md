# Windows Telehealth Assistant - System Architecture

## 1. System Overview

The Windows Telehealth Assistant uses a **hub-and-spoke architecture** where a central FastAPI backend orchestrates audio streaming, AI inference, and real-time communication between doctor and patient clients.

### High-Level Architecture

```mermaid
graph TB
    subgraph "Patient Device"
        P_UI[WPF Overlay UI]
        P_Audio[WASAPI Audio Capture]
        P_WS[WebSocket Client]
        P_Audio --> P_WS
        P_WS <--> P_UI
    end
    
    subgraph "Doctor Device"
        D_Tray[System Tray App]
        D_Audio[WASAPI Audio Capture]
        D_WS[WebSocket Client]
        D_Audio --> D_WS
        D_WS --> D_Tray
    end
    
    subgraph "Backend Server (FastAPI)"
        WS_Gateway[WebSocket Gateway]
        Session[Session Manager]
        Orchestrator[AI Orchestrator]
        Buffer[Rolling Context Buffer]
        
        WS_Gateway --> Session
        WS_Gateway --> Orchestrator
        Orchestrator --> Buffer
    end
    
    subgraph "AI Services"
        Deepgram[Deepgram Nova-2 Medical<br/>Speech-to-Text]
        OpenAI[OpenAI GPT-4o-mini<br/>Prompt Generation]
        AWS[AWS Comprehend Medical<br/>Entity Extraction]
    end
    
    P_WS <--"Binary PCM Audio<br/>+ JSON Events"--> WS_Gateway
    D_WS --"Binary PCM Audio"--> WS_Gateway
    
    WS_Gateway <--"Audio Streaming<br/>(WebSocket)"--> Deepgram
    Orchestrator --"Generate Definitions"--> AWS
    Orchestrator --"Generate Questions"--> OpenAI
    
    Deepgram --"Transcripts"--> WS_Gateway
    AWS --"Medical Entities"--> WS_Gateway
    OpenAI --"Suggestions"--> WS_Gateway
    
    WS_Gateway --"Transcript Events<br/>Glossary Events<br/>Suggestion Events"--> P_WS

    classDef patientStyle fill:#e1f5ff,stroke:#0288d1,stroke-width:2px
    classDef doctorStyle fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef backendStyle fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef aiStyle fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    
    class P_UI,P_Audio,P_WS patientStyle
    class D_Tray,D_Audio,D_WS doctorStyle
    class WS_Gateway,Session,Orchestrator,Buffer backendStyle
    class Deepgram,OpenAI,AWS aiStyle
```

---

## 2. Message Flow Diagrams

### 2.1 Audio Streaming Pipeline

```mermaid
sequenceDiagram
    participant P as Patient Mic
    participant PC as Patient Client
    participant GW as WebSocket Gateway
    participant DG as Deepgram API
    participant UI as Patient UI
    
    P->>PC: Capture Audio (WASAPI)
    Note over PC: 16kHz Mono PCM<br/>320 samples/frame
    PC->>GW: Binary Audio Frame
    GW->>DG: Forward PCM Stream
    
    DG-->>GW: Partial Transcript
    GW-->>UI: {type: "transcript", is_final: false}
    Note over UI: Show in gray/typing indicator
    
    DG-->>GW: Final Transcript
    GW-->>UI: {type: "transcript", is_final: true}
    Note over UI: Replace partial with final
```

**Latency Targets**:
- Patient Mic → Partial Transcript in UI: **< 500ms**
- Patient Mic → Final Transcript in UI: **< 1500ms**

---

### 2.2 Glossary Extraction Flow

```mermaid
sequenceDiagram
    participant DG as Deepgram API
    participant GW as WebSocket Gateway
    participant Orch as AI Orchestrator
    participant AWS as AWS Comprehend
    participant OpenAI as OpenAI API
    participant Cache as Definition Cache
    participant UI as Patient UI
    
    DG->>GW: Final Transcript
    GW->>Orch: Doctor's Final Transcript
    
    alt Not Trivial
        Orch->>AWS: ExtractEntities(text)
        AWS-->>Orch: [Metoprolol, tachycardia, ...]
        
        loop For each term
            Orch->>Cache: Check cache
            alt Cache Miss
                Orch->>OpenAI: Generate 5th-grade definition
                OpenAI-->>Orch: Definition
                Orch->>Cache: Store definition
            end
        end
        
        Orch->>GW: Glossary Match Event
        GW->>UI: {type: "glossary_match", matches: [...]}
        Note over UI: Underline terms, show tooltips
    end
```

---

### 2.3 AI Prompt Suggestion Flow

```mermaid
sequenceDiagram
    participant DG as Deepgram API
    participant Orch as AI Orchestrator
    participant Buffer as Rolling Buffer
    participant Trigger as Trigger Logic
    participant OpenAI as OpenAI API
    participant UI as Patient UI
    
    DG->>Orch: Doctor's Final Transcript
    Orch->>Buffer: Append to buffer (max 15 turns)
    
    Orch->>Trigger: Evaluate heuristics
    
    alt Trigger Conditions Met
        Note over Trigger: ✓ >30 words OR<br/>✓ Contains medical keywords<br/>✓ Not trivial<br/>✓ <6 prompts/min
        
        Trigger->>OpenAI: Generate questions (buffer context)
        Note over OpenAI: GPT-4o-mini<br/>Temp=0.7
        OpenAI-->>Trigger: ["Question 1", "Question 2"]
        
        Trigger->>UI: {type: "suggestion", questions: [...]}
        Note over UI: Display suggestion panel
    else No Trigger
        Note over Trigger: Skip (too short, trivial, rate limited)
    end
```

---

## 3. WebSocket Routing Logic

### Connection Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Connecting: Client initiates WS
    Connecting --> Authenticating: Connection established
    Authenticating --> SessionJoin: JWT valid
    Authenticating --> [*]: JWT invalid (401)
    
    SessionJoin --> Active: Session joined
    SessionJoin --> [*]: Session full / invalid
    
    Active --> Active: Audio frames & events
    Active --> Reconnecting: Network error
    Active --> [*]: Client disconnect
    
    Reconnecting --> Active: Reconnect successful
    Reconnecting --> [*]: Max retries exceeded
```

### Message Type Routing

```python
async def websocket_handler(websocket: WebSocket):
    await websocket.accept()
    
    # Initial config message (JSON)
    config = await websocket.receive_json()
    session = await authenticate_and_join(config)
    
    # Main message loop
    async for message in websocket.iter_messages():
        if isinstance(message, bytes):
            # Binary audio frame
            await forward_to_deepgram(session, message)
        else:
            # JSON control message
            event = json.loads(message)
            await handle_control(session, event)
```

---

## 4. Data Flow Architecture

### 4.1 Audio Streaming Pipeline

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Patient   │  PCM    │   FastAPI    │  PCM    │  Deepgram   │
│   WASAPI    │────────▶│  WS Gateway  │────────▶│  Nova-2 Med │
└─────────────┘  Binary └──────────────┘  WSS    └─────────────┘
                                                         │
                 ┌───────────────────────────────────────┘
                 │ Transcripts (Partial + Final)
                 ▼
         ┌──────────────┐
         │  WS Gateway  │
         └──────────────┘
                 │
                 │ Fast Path (no AI processing)
                 ▼
         ┌──────────────┐
         │  Patient UI  │
         └──────────────┘
```

**Key Characteristics**:
- **Streaming**: Continuous binary audio frames (no buffering on client)
- **Low-latency**: Direct forwarding to Deepgram (no queueing)
- **Bi-directional**: Transcripts return on same WebSocket connection

---

### 4.2 AI Orchestration Pipeline

```
┌─────────────┐
│  Deepgram   │
│   Final     │
│ Transcript  │
└─────────────┘
       │
       ▼
┌─────────────────┐
│ AI Orchestrator │◀─────┐
└─────────────────┘      │
       │                 │
       ├─────────────────┤
       │                 │
       ▼                 │
┌─────────────────┐      │
│ Rolling Buffer  │──────┘
│   (15 turns)    │
└─────────────────┘
       │
       ▼
    Trigger?
       │
       ├─── Yes ───┐
       │           │
       ▼           ▼
    Glossary    Prompts
       │           │
       ▼           ▼
  AWS Compre   OpenAI
     hend      GPT-4o-mini
       │           │
       └────┬──────┘
            ▼
       WS Gateway
            │
            ▼
       Patient UI
```

---

## 5. Subsystem Architectures

### 5.1 Rolling Context Buffer

**Purpose**: Maintain conversational context for AI prompt generation

**Structure**:
```python
from collections import deque

class RollingBuffer:
    def __init__(self, max_turns: int = 15):
        self.buffer = deque(maxlen=max_turns)
    
    def append(self, role: str, text: str):
        self.buffer.append({
            "role": role,  # "doctor" or "patient"
            "text": text,
            "timestamp": time.time()
        })
    
    def to_context_string(self) -> str:
        return "\n".join([
            f"{turn['role'].upper()}: {turn['text']}"
            for turn in self.buffer
        ])
```

**Properties**:
- **FIFO Eviction**: Oldest turn removed when buffer exceeds 15
- **Per-Session**: Each session maintains separate buffer
- **Thread-Safe**: Protected by async locks in production

---

### 5.2 Glossary Subsystem

**Architecture**:

````mermaid
graph LR
    A[Final Transcript] --> B{Trivial?}
    B -->|No| C[AWS Comprehend Medical]
    B -->|Yes| Z[Skip]
    C --> D[Extract Entities]
    D --> E{Confidence > 0.8?}
    E -->|Yes| F{In Cache?}
    E -->|No| Z
    F -->|Yes| G[Return Cached]
    F -->|No| H[OpenAI Definition]
    H --> I[Cache + Return]
    G --> J[Send to Client]
    I --> J
````

**Caching Strategy**:
```python
# In-memory cache with TTL
glossary_cache = TTLCache(maxsize=500, ttl=86400)  # 24 hours

def get_definition(term: str) -> str:
    if term in glossary_cache:
        return glossary_cache[term]
    
    definition = generate_simple_definition(term)  # OpenAI call
    glossary_cache[term] = definition
    return definition
```

---

### 5.3 Prompt Generation Subsystem

**Trigger Logic** (from TDD/TIG):

```python
def should_trigger_prompts(transcript: dict, session: Session) -> bool:
    # Rule 1: Doctor only
    if transcript["speaker_role"] != "doctor":
        return False
    
    # Rule 2: Not trivial
    if is_trivial(transcript["text"]):
        return False
    
    # Rule 3: Sufficient length
    word_count = len(transcript["text"].split())
    if word_count < 8:
        return False
    
    # Rule 4: Meaningful content
    if word_count > 30 or has_medical_keywords(transcript["text"]):
        # Rule 5: Rate limit
        if session.prompts_in_last_minute < 6:
            return True
    
    return False

def is_trivial(text: str) -> bool:
    trivial_phrases = ["hello", "hi", "can you hear me", "hold on", "okay"]
    return any(phrase in text.lower() for phrase in trivial_phrases)

def has_medical_keywords(text: str) -> bool:
    keywords = ["medication", "treatment", "diagnosis", "symptoms", "prescription"]
    return any(kw in text.lower() for kw in keywords)
```

**OpenAI System Prompt**:
```python
SYSTEM_PROMPT = """You are a helpful medical assistant helping patients ask better questions during telehealth visits.

Given a conversation between a doctor and patient, generate 1-3 follow-up questions the patient might want to ask.

Requirements:
- Questions should be specific to the current topic
- Use simple language (5th-grade reading level)
- Focus on practical concerns (side effects, timing, lifestyle)
- Do not repeat questions already asked
- Each question max 15 words

Output format:
1. Question one?
2. Question two?
"""

def generate_prompts(buffer: RollingBuffer) -> List[str]:
    context = buffer.to_context_string()
    
    response = openai.ChatCompletion.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": context}
        ],
        temperature=0.7,
        max_tokens=100
    )
    
    # Parse numbered list from response
    questions = parse_questions(response.choices[0].message.content)
    return questions[:3]  # Max 3
```

---

## 6. Security Architecture

### 6.1 Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant Auth as Auth Service
    participant GW as WebSocket Gateway
    participant Session as Session Manager
    
    C->>Auth: Login (username, password)
    Auth-->>C: JWT Token (24h expiry)
    
    C->>GW: WebSocket + JWT in config message
    GW->>GW: Validate JWT signature
    GW->>GW: Check expiration
    
    alt JWT Valid
        GW->>Session: Join session
        Session-->>GW: Session metadata
        GW-->>C: Connected
    else JWT Invalid/Expired
        GW-->>C: 401 Unauthorized
        C->>Auth: Re-authenticate
    end
```

### 6.2 Session Security Model

**Role Enforcement**:
```python
class SessionManager:
    def join_session(self, session_id: str, role: str, user_id: str):
        session = self.sessions.get(session_id)
        
        if not session:
            session = Session(session_id)
            self.sessions[session_id] = session
        
        # Enforce: only 1 doctor per session
        if role == "doctor":
            if session.has_doctor():
                raise PermissionError("Session already has a doctor")
            session.doctor_id = user_id
        else:
            session.patient_ids.append(user_id)
        
        return session
```

### 6.3 Data Protection

| Data Type | Storage | Encryption | Retention |
|-----------|---------|------------|-----------|
| **Audio Streams** | Not stored (ephemeral) | TLS 1.3 in transit | N/A |
| **Transcripts** | Not stored by default | TLS 1.3 in transit | User opt-in only |
| **Glossary Definitions** | Cached (no PHI) | TLS 1.3 | 24 hours |
| **Session Metadata** | In-memory / Redis | TLS 1.3 | Session duration |
| **JWT Tokens** | Client-side only | Signed (HS256) | 24 hours |
| **Logs** | CloudWatch / Azure Monitor | At rest + transit | 90 days |

**PHI-Safe Logging**:
```python
# WRONG - includes PHI
logger.info(f"Received transcript: {transcript_text}")

# CORRECT - no PHI
logger.info(f"Received transcript for session={session_id}, word_count={word_count}")
```

---

## 7. Frontend Architecture (C# WPF)

### 7.1 MVVM Architecture

```
┌─────────────────────────────────────────┐
│              App.xaml                   │
│  (Application Entry Point)              │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│          MainViewModel                  │
│  - SessionService                       │
│  - WebSocketService                     │
│  - AudioCaptureService                  │
└───────────────┬─────────────────────────┘
                │
        ┌───────┴────────┐
        ▼                ▼
┌──────────────┐  ┌──────────────┐
│   Patient    │  │   Doctor     │
│   Mode       │  │   Mode       │
└──────────────┘  └──────────────┘
        │                │
        ▼                ▼
┌──────────────┐  ┌──────────────┐
│ OverlayWindow│  │ TrayWindow   │
│   .xaml      │  │   .xaml      │
└──────────────┘  └──────────────┘
        │
        ├── TranscriptViewModel
        ├── GlossaryViewModel
        └── SuggestionViewModel
```

### 7.2 Service Layer

```csharp
// AudioCaptureService.cs
public class AudioCaptureService : IDisposable
{
    private WasapiCapture _capture;
    private WebSocketService _webSocket;
    
    public void StartCapture()
    {
        // Initialize WASAPI capture
        var device = MMDeviceEnumerator.DefaultAudioEndpoint(
            DataFlow.Capture, Role.Communications);
        
        _capture = new WasapiCapture(device);
        _capture.DataAvailable += OnAudioData;
        _capture.StartRecording();
    }
    
    private async void OnAudioData(object sender, WaveInEventArgs e)
    {
        // Convert to 16kHz mono if needed
        var pcmData = ConvertTo16kMono(e.Buffer, e.BytesRecorded);
        
        // Send to backend
        await _webSocket.SendBinaryAsync(pcmData);
    }
}
```

### 7.3 Threading Model

```
UI Thread (STA)
    │
    ├── XAML Rendering
    ├── User Interactions
    └── ObservableCollection Updates
    
Audio Thread (Background)
    │
    ├── WASAPI Capture Loop
    └── Audio Preprocessing
    
WebSocket Thread (Task Pool)
    │
    ├── Send Audio Frames
    ├── Receive Events
    └── Dispatch to UI Thread
```

**Thread Safety**:
```csharp
private async void OnTranscriptReceived(TranscriptEvent evt)
{
    // Background thread - dispatch to UI thread
    await Application.Current.Dispatcher.InvokeAsync(() =>
    {
        TranscriptViewModel.AddTranscript(evt);
    });
}
```

---

## 8. Deployment Topology

### 8.1 Production Architecture

```
┌─────────────────┐
│  Windows Client │
│   (Patient)     │
└────────┬────────┘
         │ WSS (TLS 1.3)
         ▼
┌─────────────────┐
│  Load Balancer  │
│  (AWS ALB/      │
│   Azure LB)     │
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐ ┌───────┐
│ Pod 1 │ │ Pod 2 │  ... (Auto-scaling)
│FastAPI│ │FastAPI│
└───┬───┘ └───┬───┘
    │         │
    └────┬────┘
         ▼
┌─────────────────┐
│  Redis          │
│  (Session Store)│
└─────────────────┘

External APIs:
  - Deepgram (WSS)
  - OpenAI (HTTPS)
  - AWS Comprehend (HTTPS)
```

### 8.2 Scaling Strategy

**Horizontal Scaling**:
- **Trigger**: CPU > 70% for 2 minutes
- **Action**: Add FastAPI pods
- **Max**: 20 pods (supports ~5000 concurrent sessions)

**Stateless Design**:
- Session state in Redis (shared across pods)
- No local file storage
- Any pod can handle any session

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| **STT Latency (P95)** | <500ms (partial) | >800ms |
| **STT Latency (P95)** | <1500ms (final) | >2000ms |
| **WebSocket Connection Success Rate** | >99% | <95% |
| **AI API Success Rate** | >98% | <95% |
| **Average Session Duration** | N/A | Monitor only |
| **Backend CPU Usage** | <70% | >85% |
| **Backend Memory Usage** | <80% | >90% |
| **Client Crash Rate** | <0.1% | >1% |

### Logging Strategy

```python
import structlog

logger = structlog.get_logger()

# Structured logging (no PHI)
logger.info(
    "transcript_processed",
    session_id=session_id,
    speaker_role=role,
    word_count=len(text.split()),
    latency_ms=latency,
    is_final=is_final
)
```

---

This architecture supports all requirements from the FRD and implements the design patterns specified in the TDD/TIG.
