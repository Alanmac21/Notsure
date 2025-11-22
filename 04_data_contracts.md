# Windows Telehealth Assistant - Data Contracts

This document defines all message schemas exchanged between client and server, with implementations in both **Python (Pydantic)** and **C# (.NET)**.

---

## 1. WebSocket Message Types

All messages follow this envelope structure:

```json
{
  "type": "message_type",
  "ts": 1700000000,  // Unix timestamp (optional)
  "payload": { }     // Message-specific data
}
```

---

## 2. Message Schemas

### 2.1 Config Message (Client → Server)

**Purpose**: Initial session join and authentication

#### JSON Schema
```json
{
  "type": "config",
  "payload": {
    "session_id": "sess_8829",
    "role": "patient",  // "doctor" | "patient"
    "sample_rate": 16000,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

#### Python (Pydantic)
```python
from pydantic import BaseModel, Field
from typing import Literal

class ConfigPayload(BaseModel):
    session_id: str = Field(..., min_length=1)
    role: Literal["doctor", "patient"]
    sample_rate: int = Field(default=16000)
    token: str = Field(..., min_length=10)

class ConfigMessage(BaseModel):
    type: Literal["config"]
    payload: ConfigPayload
```

#### C# (.NET)
```csharp
using System.Text.Json.Serialization;

public class ConfigPayload
{
    [JsonPropertyName("session_id")]
    public required string SessionId { get; set; }
    
    [JsonPropertyName("role")]
    public required string Role { get; set; }  // "doctor" or "patient"
    
    [JsonPropertyName("sample_rate")]
    public int SampleRate { get; set; } = 16000;
    
    [JsonPropertyName("token")]
    public required string Token { get; set; }
}

public class ConfigMessage
{
    [JsonPropertyName("type")]
    public string Type { get; set; } = "config";
    
    [JsonPropertyName("payload")]
    public required ConfigPayload Payload { get; set; }
}
```

---

### 2.2 Transcript Event (Server → Client)

**Purpose**: Speech-to-text results (partial and final)

#### JSON Schema
```json
{
  "type": "transcript",
  "ts": 1700000000,
  "payload": {
    "segment_id": "seg_55",
    "speaker_role": "doctor",  // "doctor" | "patient"
    "is_final": true,
    "text": "We need to start you on Metoprolol for your tachycardia.",
    "confidence": 0.96  // Optional, 0.0-1.0
  }
}
```

#### Python (Pydantic)
```python
from pydantic import BaseModel, Field
from typing import Literal, Optional

class TranscriptPayload(BaseModel):
    segment_id: str
    speaker_role: Literal["doctor", "patient"]
    is_final: bool
    text: str
    confidence: Optional[float] = Field(None, ge=0.0, le=1.0)

class TranscriptEvent(BaseModel):
    type: Literal["transcript"]
    ts: int  # Unix timestamp
    payload: TranscriptPayload
```

#### C# (.NET)
```csharp
public class TranscriptPayload
{
    [JsonPropertyName("segment_id")]
    public required string SegmentId { get; set; }
    
    [JsonPropertyName("speaker_role")]
    public required string SpeakerRole { get; set; }  // "doctor" or "patient"
    
    [JsonPropertyName("is_final")]
    public bool IsFinal { get; set; }
    
    [JsonPropertyName("text")]
    public required string Text { get; set; }
    
    [JsonPropertyName("confidence")]
    public double? Confidence { get; set; }  // Nullable
}

public class TranscriptEvent
{
    [JsonPropertyName("type")]
    public string Type { get; set; } = "transcript";
    
    [JsonPropertyName("ts")]
    public long Timestamp { get; set; }
    
    [JsonPropertyName("payload")]
    public required TranscriptPayload Payload { get; set; }
}
```

---

### 2.3 Glossary Match Event (Server → Client)

**Purpose**: Medical term definitions

#### JSON Schema
```json
{
  "type": "glossary_match",
  "payload": {
    "target_segment_id": "seg_55",
    "matches": [
      {
        "term": "Metoprolol",
        "category": "MEDICATION",
        "definition": "A beta-blocker used to treat high blood pressure and chest pain.",
        "confidence": 0.92
      },
      {
        "term": "tachycardia",
        "category": "CONDITION",
        "definition": "A heart rate that is faster than normal.",
        "confidence": 0.98
      }
    ]
  }
}
```

#### Python (Pydantic)
```python
from pydantic import BaseModel, Field
from typing import List, Literal

class GlossaryMatch(BaseModel):
    term: str
    category: Literal["MEDICATION", "CONDITION", "PROCEDURE", "ANATOMY", "TEST_TREATMENT_PROCEDURE"]
    definition: str = Field(..., max_length=150)
    confidence: float = Field(..., ge=0.0, le=1.0)

class GlossaryPayload(BaseModel):
    target_segment_id: str
    matches: List[GlossaryMatch]

class GlossaryMatchEvent(BaseModel):
    type: Literal["glossary_match"]
    payload: GlossaryPayload
```

#### C# (.NET)
```csharp
public class GlossaryMatch
{
    [JsonPropertyName("term")]
    public required string Term { get; set; }
    
    [JsonPropertyName("category")]
    public required string Category { get; set; }  // MEDICATION, CONDITION, etc.
    
    [JsonPropertyName("definition")]
    public required string Definition { get; set; }
    
    [JsonPropertyName("confidence")]
    public double Confidence { get; set; }
}

public class GlossaryPayload
{
    [JsonPropertyName("target_segment_id")]
    public required string TargetSegmentId { get; set; }
    
    [JsonPropertyName("matches")]
    public required List<GlossaryMatch> Matches { get; set; }
}

public class GlossaryMatchEvent
{
    [JsonPropertyName("type")]
    public string Type { get; set; } = "glossary_match";
    
    [JsonPropertyName("payload")]
    public required GlossaryPayload Payload { get; set; }
}
```

---

### 2.4 Suggestion Event (Server → Client)

**Purpose**: AI-generated follow-up questions

#### JSON Schema
```json
{
  "type": "suggestion",
  "payload": {
    "context": "medication_change",  // Optional context hint
    "questions": [
      "Does Metoprolol have any common side effects?",
      "Do I take this in the morning or at night?",
      "How long will I need to take this medication?"
    ]
  }
}
```

#### Python (Pydantic)
```python
from pydantic import BaseModel, Field
from typing import List, Literal, Optional

class SuggestionPayload(BaseModel):
    context: Optional[str] = None
    questions: List[str] = Field(..., min_items=1, max_items=3)

class SuggestionEvent(BaseModel):
    type: Literal["suggestion"]
    payload: SuggestionPayload
```

#### C# (.NET)
```csharp
public class SuggestionPayload
{
    [JsonPropertyName("context")]
    public string? Context { get; set; }  // Nullable
    
    [JsonPropertyName("questions")]
    public required List<string> Questions { get; set; }  // 1-3 items
}

public class SuggestionEvent
{
    [JsonPropertyName("type")]
    public string Type { get; set; } = "suggestion";
    
    [JsonPropertyName("payload")]
    public required SuggestionPayload Payload { get; set; }
}
```

---

### 2.5 Status Event (Bidirectional)

**Purpose**: Connection status, errors, and control messages

#### JSON Schema
```json
{
  "type": "status",
  "payload": {
    "code": "connected",  // "connected" | "error" | "session_joined" | "mic_muted"
    "message": "Successfully joined session sess_8829",
    "severity": "info"  // "info" | "warning" | "error"
  }
}
```

#### Python (Pydantic)
```python
from pydantic import BaseModel
from typing import Literal

class StatusPayload(BaseModel):
    code: str
    message: str
    severity: Literal["info", "warning", "error"] = "info"

class StatusEvent(BaseModel):
    type: Literal["status"]
    payload: StatusPayload
```

#### C# (.NET)
```csharp
public class StatusPayload
{
    [JsonPropertyName("code")]
    public required string Code { get; set; }
    
    [JsonPropertyName("message")]
    public required string Message { get; set; }
    
    [JsonPropertyName("severity")]
    public string Severity { get; set; } = "info";  // "info", "warning", "error"
}

public class StatusEvent
{
    [JsonPropertyName("type")]
    public string Type { get; set; } = "status";
    
    [JsonPropertyName("payload")]
    public required StatusPayload Payload { get; set; }
}
```

---

## 3. Complete Python Implementation (models.py)

```python
"""
Data models for Windows Telehealth Assistant backend
All WebSocket message schemas using Pydantic v2
"""

from pydantic import BaseModel, Field
from typing import Literal, Optional, List
from datetime import datetime

# ============================================================================
# Base Models
# ============================================================================

class BaseMessage(BaseModel):
    """Base class for all WebSocket messages"""
    type: str
    ts: Optional[int] = Field(default_factory=lambda: int(datetime.now().timestamp()))


# ============================================================================
# Config Message (Client → Server)
# ============================================================================

class ConfigPayload(BaseModel):
    session_id: str = Field(..., min_length=1, description="Unique session identifier")
    role: Literal["doctor", "patient"] = Field(..., description="User role in session")
    sample_rate: int = Field(default=16000, description="Audio sample rate in Hz")
    token: str = Field(..., min_length=10, description="JWT authentication token")


class ConfigMessage(BaseMessage):
    type: Literal["config"] = "config"
    payload: ConfigPayload


# ============================================================================
# Transcript Event (Server → Client)
# ============================================================================

class TranscriptPayload(BaseModel):
    segment_id: str = Field(..., description="Unique segment identifier")
    speaker_role: Literal["doctor", "patient"]
    is_final: bool = Field(..., description="True for final transcript, False for partial")
    text: str = Field(..., min_length=1)
    confidence: Optional[float] = Field(None, ge=0.0, le=1.0)


class TranscriptEvent(BaseMessage):
    type: Literal["transcript"] = "transcript"
    payload: TranscriptPayload


# ============================================================================
# Glossary Event (Server → Client)
# ============================================================================

class GlossaryMatch(BaseModel):
    term: str = Field(..., description="Medical term identified")
    category: Literal["MEDICATION", "CONDITION", "PROCEDURE", "ANATOMY", "TEST_TREATMENT_PROCEDURE"]
    definition: str = Field(..., max_length=150, description="5th-grade reading level definition")
    confidence: float = Field(..., ge=0.0, le=1.0)


class GlossaryPayload(BaseModel):
    target_segment_id: str = Field(..., description="Segment containing these terms")
    matches: List[GlossaryMatch] = Field(..., min_items=1)


class GlossaryMatchEvent(BaseMessage):
    type: Literal["glossary_match"] = "glossary_match"
    payload: GlossaryPayload


# ============================================================================
# Suggestion Event (Server → Client)
# ============================================================================

class SuggestionPayload(BaseModel):
    context: Optional[str] = Field(None, description="Context hint for suggestions")
    questions: List[str] = Field(..., min_items=1, max_items=3)


class SuggestionEvent(BaseMessage):
    type: Literal["suggestion"] = "suggestion"
    payload: SuggestionPayload


# ============================================================================
# Status Event (Bidirectional)
# ============================================================================

class StatusPayload(BaseModel):
    code: str = Field(..., description="Status code")
    message: str = Field(..., description="Human-readable message")
    severity: Literal["info", "warning", "error"] = "info"


class StatusEvent(BaseMessage):
    type: Literal["status"] = "status"
    payload: StatusPayload
```

---

## 4. Complete C# Implementation (Models folder)

### ConfigMessage.cs
```csharp
using System.Text.Json.Serialization;

namespace WindowsTelehealthClient.Models
{
    public class ConfigPayload
    {
        [JsonPropertyName("session_id")]
        public required string SessionId { get; set; }
        
        [JsonPropertyName("role")]
        public required string Role { get; set; }
        
        [JsonPropertyName("sample_rate")]
        public int SampleRate { get; set; } = 16000;
        
        [JsonPropertyName("token")]
        public required string Token { get; set; }
    }

    public class ConfigMessage
    {
        [JsonPropertyName("type")]
        public string Type { get; set; } = "config";
        
        [JsonPropertyName("payload")]
        public required ConfigPayload Payload { get; set; }
    }
}
```

### TranscriptEvent.cs
```csharp
using System.Text.Json.Serialization;

namespace WindowsTelehealthClient.Models
{
    public class TranscriptPayload
    {
        [JsonPropertyName("segment_id")]
        public required string SegmentId { get; set; }
        
        [JsonPropertyName("speaker_role")]
        public required string SpeakerRole { get; set; }
        
        [JsonPropertyName("is_final")]
        public bool IsFinal { get; set; }
        
        [JsonPropertyName("text")]
        public required string Text { get; set; }
        
        [JsonPropertyName("confidence")]
        public double? Confidence { get; set; }
    }

    public class TranscriptEvent
    {
        [JsonPropertyName("type")]
        public string Type { get; set; } = "transcript";
        
        [JsonPropertyName("ts")]
        public long Timestamp { get; set; }
        
        [JsonPropertyName("payload")]
        public required TranscriptPayload Payload { get; set; }
    }
}
```

### GlossaryMatchEvent.cs
```csharp
using System.Collections.Generic;
using System.Text.Json.Serialization;

namespace WindowsTelehealthClient.Models
{
    public class GlossaryMatch
    {
        [JsonPropertyName("term")]
        public required string Term { get; set; }
        
        [JsonPropertyName("category")]
        public required string Category { get; set; }
        
        [JsonPropertyName("definition")]
        public required string Definition { get; set; }
        
        [JsonPropertyName("confidence")]
        public double Confidence { get; set; }
    }

    public class GlossaryPayload
    {
        [JsonPropertyName("target_segment_id")]
        public required string TargetSegmentId { get; set; }
        
        [JsonPropertyName("matches")]
        public required List<GlossaryMatch> Matches { get; set; }
    }

    public class GlossaryMatchEvent
    {
        [JsonPropertyName("type")]
        public string Type { get; set; } = "glossary_match";
        
        [JsonPropertyName("payload")]
        public required GlossaryPayload Payload { get; set; }
    }
}
```

### SuggestionEvent.cs
```csharp
using System.Collections.Generic;
using System.Text.Json.Serialization;

namespace WindowsTelehealthClient.Models
{
    public class SuggestionPayload
    {
        [JsonPropertyName("context")]
        public string? Context { get; set; }
        
        [JsonPropertyName("questions")]
        public required List<string> Questions { get; set; }
    }

    public class SuggestionEvent
    {
        [JsonPropertyName("type")]
        public string Type { get; set; } = "suggestion";
        
        [JsonPropertyName("payload")]
        public required SuggestionPayload Payload { get; set; }
    }
}
```

### StatusEvent.cs
```csharp
using System.Text.Json.Serialization;

namespace WindowsTelehealthClient.Models
{
    public class StatusPayload
    {
        [JsonPropertyName("code")]
        public required string Code { get; set; }
        
        [JsonPropertyName("message")]
        public required string Message { get; set; }
        
        [JsonPropertyName("severity")]
        public string Severity { get; set; } = "info";
    }

    public class StatusEvent
    {
        [JsonPropertyName("type")]
        public string Type { get; set; } = "status";
        
        [JsonPropertyName("payload")]
        public required StatusPayload Payload { get; set; }
    }
}
```

---

## 5. Usage Examples

### Python Backend - Sending Transcript
```python
from models import TranscriptEvent, TranscriptPayload

transcript = TranscriptEvent(
    payload=TranscriptPayload(
        segment_id="seg_123",
        speaker_role="doctor",
        is_final=True,
        text="Take this medication twice daily.",
        confidence=0.94
    )
)

await websocket.send_json(transcript.model_dump())
```

### C# Client - Parsing Transcript
```csharp
using System.Text.Json;
using WindowsTelehealthClient.Models;

var json = await websocket.ReceiveAsync();
var evt = JsonSerializer.Deserialize<TranscriptEvent>(json);

if (evt.Payload.IsFinal)
{
    TranscriptViewModel.AddFinalTranscript(evt.Payload);
}
else
{
    TranscriptViewModel.UpdatePartialTranscript(evt.Payload);
}
```

---

## 6. Validation Rules

| Field | Rule | Error if Violated |
|-------|------|-------------------|
| `session_id` | Length >= 1 | "Session ID required" |
| `role` | Must be "doctor" or "patient" | "Invalid role" |
| `sample_rate` | Typically 16000 | "Unsupported sample rate" |
| `token` | Length >= 10, valid JWT | "Invalid authentication token" |
| `text` | Length >= 1 | "Empty transcript text" |
| `confidence` | 0.0 <= x <= 1.0 | "Invalid confidence score" |
| `questions` | 1-3 items | "Invalid question count" |
| `definition` | Length <= 150 | "Definition too long" |

---

All data contracts are type-safe and validated at serialization/deserialization boundaries.
