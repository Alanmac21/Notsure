# Windows Telehealth Assistant - Backend Implementation (Python FastAPI)

This document provides complete backend implementation scaffolding for the FastAPI server.

---

## Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app + startup
│   ├── config.py               # Configuration management
│   ├── models.py               # Pydantic schemas (see data_contracts.md)
│   ├── ws_gateway.py           # WebSocket endpoint
│   ├── session.py              # Session management
│   ├── security.py             # JWT validation
│   ├── deepgram_client.py      # Deepgram streaming
│   ├── orchestrator.py         # AI orchestration
│   ├── glossary.py             # AWS Comprehend wrapper
│   └── prompts.py              # OpenAI integration
├── tests/
│   ├── __init__.py
│   ├── test_session.py
│   ├── test_security.py
│   ├── test_orchestrator.py
│   └── test_websocket.py
├── Dockerfile
├── requirements.txt
├── .env.example
└── README.md
```

---

## File Implementations

### 1. requirements.txt
```txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
websockets==12.0
pydantic==2.5.0
pydantic-settings==2.1.0
python-jose[cryptography]==3.3.0
python-multipart==0.0.6
deepgram-sdk==3.2.0
openai==1.3.5
boto3==1.29.7
redis==5.0.1
python-dotenv==1.0.0
structlog==23.2.0
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0
httpx==0.25.1
```

---

### 2. app/config.py
```python
"""
Configuration management using pydantic-settings
"""

from pydantic_settings import BaseSettings, SettingsConfigDict
from typing import Optional


class Settings(BaseSettings):
    """Application settings loaded from environment variables"""
    
    # Server
    host: str = "0.0.0.0"
    port: int = 8000
    debug: bool = False
    
    # Security
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    jwt_expiration_hours: int = 24
    
    # External APIs
    deepgram_api_key: str
    openai_api_key: str
    aws_access_key_id: str
    aws_secret_access_key: str
    aws_region: str = "us-east-1"
    
    # Redis (for session storage at scale)
    redis_url: Optional[str] = None  # e.g., "redis://localhost:6379"
    
    # AI Configuration
    openai_model: str = "gpt-4o-mini"
    openai_temperature: float = 0.7
    openai_max_tokens: int = 100
    
    # Rolling buffer
    max_buffer_turns: int = 15
    
    # Rate limiting
    max_prompts_per_minute: int = 6
    
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False
    )


# Global settings instance
settings = Settings()
```

---

### 3. app/main.py
```python
"""
FastAPI application entry point
"""

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
import structlog

from app.config import settings
from app.ws_gateway import router as ws_router

# Configure structured logging
structlog.configure(
    processors=[
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ]
)

logger = structlog.get_logger()

# Create FastAPI app
app = FastAPI(
    title="Windows Telehealth Assistant API",
    version="1.0.0",
    debug=settings.debug
)

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Restrict in production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include WebSocket router
app.include_router(ws_router)


@app.on_event("startup")
async def startup_event():
    """Initialize services on startup"""
    logger.info("application_startup", host=settings.host, port=settings.port)


@app.on_event("shutdown")
async def shutdown_event():
    """Cleanup on shutdown"""
    logger.info("application_shutdown")


@app.get("/health")
async def health_check():
    """Health check endpoint"""
    return {"status": "healthy", "version": "1.0.0"}


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "app.main:app",
        host=settings.host,
        port=settings.port,
        reload=settings.debug,
        log_level="debug" if settings.debug else "info"
    )
```

---

### 4. app/security.py
```python
"""
JWT authentication and validation
"""

from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from fastapi import HTTPException, status
import structlog

from app.config import settings

logger = structlog.get_logger()


def create_access_token(user_id: str, role: str) -> str:
    """
    Generate a JWT token for a user
    
    Args:
        user_id: Unique user identifier
        role: User role ("doctor" or "patient")
    
    Returns:
        JWT token string
    """
    expire = datetime.utcnow() + timedelta(hours=settings.jwt_expiration_hours)
    
    payload = {
        "sub": user_id,
        "role": role,
        "exp": expire,
        "iat": datetime.utcnow()
    }
    
    token = jwt.encode(payload, settings.jwt_secret, algorithm=settings.jwt_algorithm)
    return token


def validate_token(token: str) -> dict:
    """
    Validate and decode a JWT token
    
    Args:
        token: JWT token string
    
    Returns:
        Decoded payload containing user_id and role
    
    Raises:
        HTTPException: If token is invalid or expired
    """
    try:
        payload = jwt.decode(
            token,
            settings.jwt_secret,
            algorithms=[settings.jwt_algorithm]
        )
        
        user_id: str = payload.get("sub")
        role: str = payload.get("role")
        
        if user_id is None or role is None:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid token payload"
            )
        
        logger.info("token_validated", user_id=user_id, role=role)
        return {"user_id": user_id, "role": role}
        
    except JWTError as e:
        logger.warning("token_validation_failed", error=str(e))
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Could not validate credentials"
        )
```

---

### 5. app/session.py
```python
"""
Session management for multi-user collaboration
"""

from typing import Dict, List, Optional
from dataclasses import dataclass, field
from fastapi import WebSocket, HTTPException
import structlog

logger = structlog.get_logger()


@dataclass
class Session:
    """Represents a telehealth session"""
    session_id: str
    doctor_id: Optional[str] = None
    doctor_ws: Optional[WebSocket] = None
    patient_ids: List[str] = field(default_factory=list)
    patient_ws_list: List[WebSocket] = field(default_factory=list)
    created_at: float = field(default_factory=lambda: __import__('time').time())
    
    def has_doctor(self) -> bool:
        """Check if session has a doctor"""
        return self.doctor_id is not None
    
    def add_doctor(self, user_id: str, websocket: WebSocket):
        """Add doctor to session"""
        if self.has_doctor():
            raise HTTPException(status_code=403, detail="Session already has a doctor")
        self.doctor_id = user_id
        self.doctor_ws = websocket
    
    def add_patient(self, user_id: str, websocket: WebSocket):
        """Add patient to session"""
        self.patient_ids.append(user_id)
        self.patient_ws_list.append(websocket)
    
    def remove_user(self, user_id: str):
        """Remove user from session"""
        if self.doctor_id == user_id:
            self.doctor_id = None
            self.doctor_ws = None
        elif user_id in self.patient_ids:
            idx = self.patient_ids.index(user_id)
            self.patient_ids.pop(idx)
            self.patient_ws_list.pop(idx)
    
    def get_all_websockets(self) -> List[WebSocket]:
        """Get all active websockets"""
        sockets = []
        if self.doctor_ws:
            sockets.append(self.doctor_ws)
        sockets.extend(self.patient_ws_list)
        return sockets


class SessionManager:
    """Manages all active sessions"""
    
    def __init__(self):
        self.sessions: Dict[str, Session] = {}
    
    def create_or_get_session(self, session_id: str) -> Session:
        """Create new session or get existing one"""
        if session_id not in self.sessions:
            self.sessions[session_id] = Session(session_id=session_id)
            logger.info("session_created", session_id=session_id)
        return self.sessions[session_id]
    
    def join_session(
        self,
        session_id: str,
        user_id: str,
        role: str,
        websocket: WebSocket
    ) -> Session:
        """
        Add user to a session
        
        Args:
            session_id: Session identifier
            user_id: User identifier
            role: "doctor" or "patient"
            websocket: User's WebSocket connection
        
        Returns:
            Session object
        
        Raises:
            HTTPException: If role constraints violated
        """
        session = self.create_or_get_session(session_id)
        
        if role == "doctor":
            session.add_doctor(user_id, websocket)
        else:
            session.add_patient(user_id, websocket)
        
        logger.info(
            "user_joined_session",
            session_id=session_id,
            user_id=user_id,
            role=role
        )
        
        return session
    
    def leave_session(self, session_id: str, user_id: str):
        """Remove user from session"""
        if session_id in self.sessions:
            session = self.sessions[session_id]
            session.remove_user(user_id)
            
            # Clean up empty sessions
            if not session.patient_ids and not session.doctor_id:
                del self.sessions[session_id]
                logger.info("session_deleted", session_id=session_id)
            else:
                logger.info("user_left_session", session_id=session_id, user_id=user_id)


# Global session manager instance
session_manager = SessionManager()
```

---

### 6. app/ws_gateway.py
```python
"""
WebSocket gateway for audio streaming and events
"""

from fastapi import APIRouter, WebSocket, WebSocketDisconnect
import json
import structlog

from app.models import ConfigMessage, StatusEvent, StatusPayload
from app.security import validate_token
from app.session import session_manager
from app.deepgram_client import DeepgramClient
from app.orchestrator import process_final_transcript

logger = structlog.get_logger()
router = APIRouter()


@router.websocket("/ws/session")
async def websocket_endpoint(websocket: WebSocket):
    """
    WebSocket endpoint for audio streaming and event handling
    
    Accepts:
        - Initial JSON config message with session_id, role, token
        - Binary audio frames (PCM 16kHz mono)
        - Control messages (JSON)
    
    Sends:
        - Transcript events (partial + final)
        - Glossary match events
        - Suggestion events
        - Status events
    """
    await websocket.accept()
    
    user_id: str = ""
    session_id: str = ""
    role: str = ""
    deepgram_client: DeepgramClient = None
    
    try:
        # 1. Receive and validate config message
        config_data = await websocket.receive_json()
        config = ConfigMessage(**config_data)
        
        # 2. Validate JWT
        token_payload = validate_token(config.payload.token)
        user_id = token_payload["user_id"]
        role = config.payload.role
        session_id = config.payload.session_id
        
        # 3. Join session
        session = session_manager.join_session(session_id, user_id, role, websocket)
        
        # 4. Initialize Deepgram streaming client
        deepgram_client = DeepgramClient(
            session_id=session_id,
            user_role=role,
            websocket=websocket
        )
        await deepgram_client.connect()
        
        # 5. Send connection success status
        await websocket.send_json(
            StatusEvent(
                payload=StatusPayload(
                    code="session_joined",
                    message=f"Successfully joined session {session_id}",
                    severity="info"
                )
            ).model_dump()
        )
        
        logger.info(
            "websocket_connected",
            session_id=session_id,
            user_id=user_id,
            role=role
        )
        
        # 6. Main message loop
        while True:
            message = await websocket.receive()
            
            if "bytes" in message:
                # Binary audio frame -> forward to Deepgram
                audio_data = message["bytes"]
                await deepgram_client.send_audio(audio_data)
                
            elif "text" in message:
                # JSON control message
                event = json.loads(message["text"])
                await handle_control_message(event, session_id, user_id)
    
    except WebSocketDisconnect:
        logger.info("websocket_disconnected", session_id=session_id, user_id=user_id)
    
    except Exception as e:
        logger.error("websocket_error", error=str(e), session_id=session_id)
        await websocket.send_json(
            StatusEvent(
                payload=StatusPayload(
                    code="error",
                    message=str(e),
                    severity="error"
                )
            ).model_dump()
        )
    
    finally:
        # Cleanup
        if deepgram_client:
            await deepgram_client.disconnect()
        if session_id and user_id:
            session_manager.leave_session(session_id, user_id)


async def handle_control_message(event: dict, session_id: str, user_id: str):
    """Handle JSON control messages from client"""
    event_type = event.get("type")
    
    if event_type == "mic_muted":
        logger.info("mic_muted", session_id=session_id, user_id=user_id)
    
    elif event_type == "mic_unmuted":
        logger.info("mic_unmuted", session_id=session_id, user_id=user_id)
    
    # Add other control message handlers as needed
```

---

### 7. app/deepgram_client.py
```python
"""
Deepgram streaming client for real-time speech-to-text
"""

from deepgram import DeepgramClient as DG, DeepgramClientOptions, LiveTranscriptionEvents, LiveOptions
from fastapi import WebSocket
import structlog
import asyncio

from app.config import settings
from app.models import TranscriptEvent, TranscriptPayload
from app.orchestrator import process_final_transcript

logger = structlog.get_logger()


class DeepgramClient:
    """Manages Deepgram WebSocket connection for STT"""
    
    def __init__(self, session_id: str, user_role: str, websocket: WebSocket):
        self.session_id = session_id
        self.user_role = user_role
        self.client_websocket = websocket
        self.deepgram = None
        self.connection = None
        self.segment_counter = 0
    
    async def connect(self):
        """Establish connection to Deepgram"""
        try:
            # Initialize Deepgram client
            config = DeepgramClientOptions(api_key=settings.deepgram_api_key)
            self.deepgram = DG(config)
            
            # Create live transcription connection
            self.connection = self.deepgram.listen.asynclive.v("1")
            
            # Register event handlers
            self.connection.on(LiveTranscriptionEvents.Transcript, self.on_transcript)
            self.connection.on(LiveTranscriptionEvents.Error, self.on_error)
            
            # Start connection with medical model
            options = LiveOptions(
                model="nova-2-medical",
                smart_format=True,
                punctuate=True,
                numerals=True,
                interim_results=True  # Enable partial transcripts
            )
            
            await self.connection.start(options)
            logger.info("deepgram_connected", session_id=self.session_id, role=self.user_role)
            
        except Exception as e:
            logger.error("deepgram_connection_failed", error=str(e))
            raise
    
    async def send_audio(self, audio_data: bytes):
        """Send audio frame to Deepgram"""
        if self.connection:
            self.connection.send(audio_data)
    
    async def on_transcript(self, *args, **kwargs):
        """Handle transcript events from Deepgram"""
        result = kwargs.get("result")
        
        if not result or not result.channel or not result.channel.alternatives:
            return
        
        transcript_text = result.channel.alternatives[0].transcript
        is_final = result.is_final
        confidence = result.channel.alternatives[0].confidence if is_final else None
        
        if not transcript_text:
            return
        
        # Generate segment ID
        self.segment_counter += 1
        segment_id = f"seg_{self.session_id}_{self.segment_counter}"
        
        # Create transcript event
        event = TranscriptEvent(
            payload=TranscriptPayload(
                segment_id=segment_id,
                speaker_role=self.user_role,
                is_final=is_final,
                text=transcript_text,
                confidence=confidence
            )
        )
        
        # Send to client
        await self.client_websocket.send_json(event.model_dump())
        
        # If final, trigger AI processing
        if is_final and self.user_role == "doctor":
            asyncio.create_task(
                process_final_transcript(self.session_id, transcript_text, self.client_websocket)
            )
        
        logger.info(
            "transcript_generated",
            session_id=self.session_id,
            role=self.user_role,
            is_final=is_final,
            word_count=len(transcript_text.split())
        )
    
    async def on_error(self, *args, **kwargs):
        """Handle Deepgram errors"""
        error = kwargs.get("error")
        logger.error("deepgram_error", error=str(error), session_id=self.session_id)
    
    async def disconnect(self):
        """Close Deepgram connection"""
        if self.connection:
            await self.connection.finish()
            logger.info("deepgram_disconnected", session_id=self.session_id)
```

---

### 8. app/orchestrator.py
```python
"""
AI Orchestrator - manages rolling buffer, triggers glossary and prompts
"""

from collections import deque
from typing import Dict, Deque
import asyncio
import time
import structlog
from fastapi import WebSocket

from app.config import settings
from app.glossary import extract_glossary
from app.prompts import generate_suggestions

logger = structlog.get_logger()


class RollingBuffer:
    """Maintains conversational context per session"""
    
    def __init__(self, max_turns: int = 15):
        self.buffer: Deque[dict] = deque(maxlen=max_turns)
        self.last_prompt_time: float = 0
        self.prompts_in_last_minute: int = 0
    
    def append(self, role: str, text: str):
        """Add a conversational turn"""
        self.buffer.append({
            "role": role,
            "text": text,
            "timestamp": time.time()
        })
    
    def to_context_string(self) -> str:
        """Convert buffer to formatted context string"""
        return "\n".join([
            f"{turn['role'].upper()}: {turn['text']}"
            for turn in self.buffer
        ])
    
    def can_generate_prompt(self) -> bool:
        """Check if rate limit allows prompt generation"""
        current_time = time.time()
        
        # Reset counter if more than 60 seconds have passed
        if current_time - self.last_prompt_time > 60:
            self.prompts_in_last_minute = 0
        
        return self.prompts_in_last_minute < settings.max_prompts_per_minute


# Global buffers per session
session_buffers: Dict[str, RollingBuffer] = {}


def get_buffer(session_id: str) -> RollingBuffer:
    """Get or create rolling buffer for session"""
    if session_id not in session_buffers:
        session_buffers[session_id] = RollingBuffer(settings.max_buffer_turns)
    return session_buffers[session_id]


async def process_final_transcript(session_id: str, text: str, websocket: WebSocket):
    """
    Process final transcript and trigger AI features
    
    Implements trigger logic from TDD/TIG:
    - Append to rolling buffer
    - Check triviality filter
    - Trigger glossary extraction
    - Trigger prompt generation (if heuristics met)
    """
    buffer = get_buffer(session_id)
    buffer.append("doctor", text)
    
    # Triviality filter
    if is_trivial(text):
        logger.debug("transcript_trivial", session_id=session_id, text=text)
        return
    
    word_count = len(text.split())
    
    # Skip very short transcripts
    if word_count < 8:
        logger.debug("transcript_too_short", session_id=session_id, word_count=word_count)
        return
    
    # Always trigger glossary extraction for medical content
    asyncio.create_task(extract_glossary(session_id, text, websocket))
    
    # Trigger prompt generation if conditions met
    if should_trigger_prompts(text, word_count, buffer):
        asyncio.create_task(generate_suggestions(session_id, buffer, websocket))
        buffer.last_prompt_time = time.time()
        buffer.prompts_in_last_minute += 1


def is_trivial(text: str) -> bool:
    """Filter out trivial/phatic speech"""
    trivial_phrases = [
        "hello", "hi", "hey",
        "can you hear me", "are you there",
        "hold on", "one second", "wait",
        "okay", "ok", "yeah", "yes", "no",
        "bye", "goodbye", "see you"
    ]
    
    text_lower = text.lower().strip()
    
    # Check if entire text is trivial phrase
    if text_lower in trivial_phrases:
        return True
    
    # Check if text is very short and only contains trivial words
    words = text_lower.split()
    if len(words) <= 3:
        return any(phrase in text_lower for phrase in trivial_phrases)
    
    return False


def should_trigger_prompts(text: str, word_count: int, buffer: RollingBuffer) -> bool:
    """
    Heuristics for prompt generation trigger
    
    Triggers if:
    - Meaningful monologue (>30 words) OR
    - Contains medical keywords
    - AND rate limit not exceeded
    """
    # Check rate limit
    if not buffer.can_generate_prompt():
        logger.debug("prompt_rate_limited")
        return False
    
    # Long monologue trigger
    if word_count > 30:
        return True
    
    # Medical keyword trigger
    medical_keywords = [
        "medication", "prescription", "drug",
        "treatment", "therapy",
        "diagnosis", "condition",
        "symptoms", "side effects",
        "surgery", "procedure",
        "test", "results"
    ]
    
    text_lower = text.lower()
    if any(keyword in text_lower for keyword in medical_keywords):
        return True
    
    return False
```

---

Due to length constraints, I'll create the remaining files (glossary.py, prompts.py, tests, Dockerfile) in the next deliverable artifact.

This backend scaffolding provides:
✅ Complete FastAPI app structure
✅ JWT authentication
✅ Session management with doctor/patient roles
✅ WebSocket gateway with Deepgram integration
✅ Rolling buffer with trigger logic
✅ Structured logging throughout
✅ Configuration management

Next: Glossary, Prompts, Tests, Dockerfile, and Frontend scaffolding.
