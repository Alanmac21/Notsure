# Windows Telehealth Assistant - Backend Implementation (Part 2)

## Continued from 05_backend_implementation.md

---

### 9. app/glossary.py
```python
"""
AWS Comprehend Medical integration for medical term extraction
"""

import boto3
from typing import List
import structlog
from  fastapi import WebSocket
from cachetools import TTLCache
import openai

from app.config import settings
from app.models import GlossaryMatchEvent, GlossaryPayload, GlossaryMatch

logger = structlog.get_logger()

# Definition cache (24 hour TTL)
definition_cache = TTLCache(maxsize=500, ttl=86400)

# AWS Comprehend Medical client
comprehend = boto3.client(
    'comprehendmedical',
    aws_access_key_id=settings.aws_access_key_id,
    aws_secret_access_key=settings.aws_secret_access_key,
    region_name=settings.aws_region
)

# OpenAI client for definitions
openai_client = openai.Client(api_key=settings.openai_api_key)


async def extract_glossary(session_id: str, text: str, websocket: WebSocket):
    """
    Extract medical entities and generate simple definitions
    
    Args:
        session_id: Session identifier (for segment ID)
        text: Final transcript text
        websocket: Client websocket to send glossary events
    """
    try:
        # 1. Extract medical entities using AWS Comprehend Medical
        response = comprehend.detect_entities_v2(Text=text)
        
        entities = response.get('Entities', [])
        
        # 2. Filter high-confidence entities
        filtered_entities = [
            entity for entity in entities
            if entity['Score'] >= 0.8  # 80% confidence threshold
            and entity['Category'] in [
                'MEDICATION', 
                'DX_NAME',  # Diagnosis/Condition
                'PROCEDURE_NAME',
                'ANATOMY',
                'TEST_TREATMENT_PROCEDURE'
            ]
        ]
        
        if not filtered_entities:
            logger.debug("no_glossary_matches", session_id=session_id)
            return
        
        # 3. Generate definitions
        matches: List[GlossaryMatch] = []
        
        for entity in filtered_entities:
            term = entity['Text']
            category = normalize_category(entity['Category'])
            confidence = entity['Score']
            
            # Get cached or generate new definition
            definition = get_or_generate_definition(term, category)
            
            if definition:
                matches.append(GlossaryMatch(
                    term=term,
                    category=category,
                    definition=definition,
                    confidence=confidence
                ))
        
        if not matches:
            return
        
        # 4. Send glossary event to client
        event = GlossaryMatchEvent(
            payload=GlossaryPayload(
                target_segment_id=f"seg_{session_id}",  # Link to transcript segment
                matches=matches
            )
        )
        
        await websocket.send_json(event.model_dump())
        
        logger.info(
            "glossary_extracted",
            session_id=session_id,
            term_count=len(matches)
        )
    
    except Exception as e:
        logger.error("glossary_extraction_failed", error=str(e), session_id=session_id)


def normalize_category(aws_category: str) -> str:
    """Map AWS categories to our schema"""
    mapping = {
        'MEDICATION': 'MEDICATION',
        'DX_NAME': 'CONDITION',
        'PROCEDURE_NAME': 'PROCEDURE',
        'ANATOMY': 'ANATOMY',
        'TEST_TREATMENT_PROCEDURE': 'TEST_TREATMENT_PROCEDURE'
    }
    return mapping.get(aws_category, 'CONDITION')


def get_or_generate_definition(term: str, category: str) -> str:
    """
    Get cached definition or generate new one using OpenAI
    
    Args:
        term: Medical term
        category: Entity category
    
    Returns:
        Simple, 5th-grade level definition (max 150 chars)
    """
    cache_key = term.lower()
    
    # Check cache
    if cache_key in definition_cache:
        logger.debug("definition_cache_hit", term=term)
        return definition_cache[cache_key]
    
    # Generate using OpenAI
    try:
        system_prompt = f"""You are a medical educator. Explain medical terms at a 5th-grade reading level.
        
Rules:
- Maximum 30 words
- Use simple, everyday language
- Avoid medical jargon
- Be accurate but accessible"""
        
        user_prompt = f"Explain '{term}' ({category.lower()}) in simple terms:"
        
        response = openai_client.chat.completions.create(
            model=settings.openai_model,
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_prompt}
            ],
            temperature=0.3,  # Lower temperature for consistency
            max_tokens=60
        )
        
        definition = response.choices[0].message.content.strip()
        
        # Enforce max length
        if len(definition) > 150:
            definition = definition[:147] + "..."
        
        # Cache the definition
        definition_cache[cache_key] = definition
        
        logger.info("definition_generated", term=term, definition_length=len(definition))
        return definition
    
    except Exception as e:
        logger.error("definition_generation_failed", error=str(e), term=term)
        return "Definition unavailable."
```

---

### 10. app/prompts.py
```python
"""
OpenAI integration for contextual question generation
"""

import openai
import structlog
from fastapi import WebSocket
from typing import List

from app.config import settings
from app.models import SuggestionEvent, SuggestionPayload
from app.orchestrator import RollingBuffer

logger = structlog.get_logger()

openai_client = openai.Client(api_key=settings.openai_api_key)


SYSTEM_PROMPT = """You are a helpful medical assistant helping patients ask better questions during telehealth visits.

Given a conversation between a doctor and patient, generate 1-3 follow-up questions the patient might want to ask.

Requirements:
- Questions should be specific to the current topic
- Use simple language (5th-grade reading level)
- Focus on practical concerns (side effects, timing, dosage, lifestyle, when to call back)
- Do not repeat questions already asked
- Each question max 15 words
- Be conversational and natural

Output format (just the numbered list, nothing else):
1. Question one?
2. Question two?
3. Question three?"""


async def generate_suggestions(session_id: str, buffer: RollingBuffer, websocket: WebSocket):
    """
    Generate contextual follow-up questions using OpenAI
    
    Args:
        session_id: Session identifier
        buffer: Rolling conversation buffer
        websocket: Client websocket to send suggestions
    """
    try:
        # Build context string from buffer
        context = buffer.to_context_string()
        
        if not context:
            logger.debug("empty_buffer", session_id=session_id)
            return
        
        # Call OpenAI API
        response = openai_client.chat.completions.create(
            model=settings.openai_model,
            messages=[
                {"role": "system", "content": SYSTEM_PROMPT},
                {"role": "user", "content": f"Conversation:\n{context}\n\nGenerate follow-up questions:"}
            ],
            temperature=settings.openai_temperature,
            max_tokens=settings.openai_max_tokens
        )
        
        # Parse response
        raw_text = response.choices[0].message.content.strip()
        questions = parse_questions(raw_text)
        
        if not questions:
            logger.debug("no_questions_generated", session_id=session_id)
            return
        
        # Send suggestion event
        event = SuggestionEvent(
            payload=SuggestionPayload(
                context="doctor_explanation",
                questions=questions[:3]  # Max 3 questions
            )
        )
        
        await websocket.send_json(event.model_dump())
        
        logger.info(
            "suggestions_generated",
            session_id=session_id,
            question_count=len(questions)
        )
    
    except Exception as e:
        logger.error("suggestion_generation_failed", error=str(e), session_id=session_id)


def parse_questions(text: str) -> List[str]:
    """
    Parse numbered list of questions from GPT response
    
    Args:
        text: Raw GPT response
    
    Returns:
        List of questions (without numbering)
    """
    questions = []
    
    for line in text.split('\n'):
        line = line.strip()
        
        # Skip empty lines
        if not line:
            continue
        
        # Remove leading numbering (1. , 1) , - , etc.)
        if line[0].isdigit():
            line = line.lstrip('0123456789.)-').strip()
        elif line.startswith('-') or line.startswith('•'):
            line = line[1:].strip()
        
        # Only add if it looks like a question
        if line and (line.endswith('?') or len(line.split()) > 3):
            questions.append(line)
    
    return questions
```

---

### 11. Dockerfile
```dockerfile
# Multi-stage Docker build for FastAPI backend

FROM python:3.11-slim as builder

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# ============================================================================
# Final stage
FROM python:3.11-slim

WORKDIR /app

# Copy dependencies from builder
COPY --from=builder /root/.local /root/.local

# Copy application code
COPY app/ ./app/

# Set Python path
ENV PATH=/root/.local/bin:$PATH
ENV PYTHONUNBUFFERED=1

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

### 12. .env.example
```bash
# Server Configuration
DEBUG=false
HOST=0.0.0.0
PORT=8000

# Security
JWT_SECRET=your-secret-key-change-this-in-production
JWT_ALGORITHM=HS256
JWT_EXPIRATION_HOURS=24

# External APIs
DEEPGRAM_API_KEY=your-deepgram-api-key
OPENAI_API_KEY=your-openai-api-key
AWS_ACCESS_KEY_ID=your-aws-access-key
AWS_SECRET_ACCESS_KEY=your-aws-secret-key
AWS_REGION=us-east-1

# Redis (optional, for session storage at scale)
REDIS_URL=redis://localhost:6379

# AI Configuration
OPENAI_MODEL=gpt-4o-mini
OPENAI_TEMPERATURE=0.7
OPENAI_MAX_TOKENS=100

# Rolling Buffer
MAX_BUFFER_TURNS=15

# Rate Limiting
MAX_PROMPTS_PER_MINUTE=6
```

---

### 13. tests/test_session.py
```python
"""
Unit tests for session management
"""

import pytest
from fastapi import HTTPException, WebSocket
from app.session import Session, SessionManager


class MockWebSocket:
    """Mock WebSocket for testing"""
    pass


def test_session_creation():
    """Test session creation"""
    session = Session(session_id="test_123")
    assert session.session_id == "test_123"
    assert not session.has_doctor()
    assert len(session.patient_ids) == 0


def test_add_doctor():
    """Test adding doctor to session"""
    session = Session(session_id="test_123")
    ws = MockWebSocket()
    
    session.add_doctor("doctor_1", ws)
    assert session.has_doctor()
    assert session.doctor_id == "doctor_1"


def test_add_second_doctor_fails():
    """Test that second doctor cannot join"""
    session = Session(session_id="test_123")
    ws1 = MockWebSocket()
    ws2 = MockWebSocket()
    
    session.add_doctor("doctor_1", ws1)
    
    with pytest.raises(HTTPException) as exc_info:
        session.add_doctor("doctor_2", ws2)
    
    assert exc_info.value.status_code == 403


def test_add_multiple_patients():
    """Test adding multiple patients"""
    session = Session(session_id="test_123")
    ws1 = MockWebSocket()
    ws2 = MockWebSocket()
    
    session.add_patient("patient_1", ws1)
    session.add_patient("patient_2", ws2)
    
    assert len(session.patient_ids) == 2
    assert "patient_1" in session.patient_ids
    assert "patient_2" in session.patient_ids


def test_session_manager():
    """Test SessionManager operations"""
    manager = SessionManager()
    ws = MockWebSocket()
    
    # Join new session
    session = manager.join_session("sess_1", "user_1", "doctor", ws)
    assert session.session_id == "sess_1"
    assert session.has_doctor()
    
    # Join existing session as patient
    session2 = manager.join_session("sess_1", "user_2", "patient", ws)
    assert session2.session_id == "sess_1"
    assert len(session2.patient_ids) == 1


def test_session_cleanup():
    """Test session cleanup when empty"""
    manager = SessionManager()
    ws = MockWebSocket()
    
    manager.join_session("sess_1", "user_1", "doctor", ws)
    manager.join_session("sess_1", "user_2", "patient", ws)
    
    # Remove all users
    manager.leave_session("sess_1", "user_1")
    manager.leave_session("sess_1", "user_2")
    
    # Session should be deleted
    assert "sess_1" not in manager.sessions
```

---

### 14. tests/test_orchestrator.py
```python
"""
Unit tests for AI orchestrator and trigger logic
"""

import pytest
from app.orchestrator import (
    RollingBuffer,
    is_trivial,
    should_trigger_prompts
)


def test_rolling_buffer_fifo():
    """Test FIFO eviction in rolling buffer"""
    buffer = RollingBuffer(max_turns=3)
    
    buffer.append("doctor", "First")
    buffer.append("patient", "Second")
    buffer.append("doctor", "Third")
    buffer.append("patient", "Fourth")  # Should evict "First"
    
    assert len(buffer.buffer) == 3
    assert buffer.buffer[0]["text"] == "Second"
    assert buffer.buffer[2]["text"] == "Fourth"


def test_is_trivial():
    """Test triviality filter"""
    assert is_trivial("Hello")
    assert is_trivial("Can you hear me")
    assert is_trivial("Okay")
    assert not is_trivial("You need to take this medication twice daily")


def test_should_trigger_prompts_long_monologue():
    """Test trigger on long monologue (>30 words)"""
    buffer = RollingBuffer()
    
    long_text = " ".join(["word"] * 35)
    assert should_trigger_prompts(long_text, 35, buffer)


def test_should_trigger_prompts_medical_keywords():
    """Test trigger on medical keywords"""
    buffer = RollingBuffer()
    
    text = "I'm prescribing you this medication"
    word_count = len(text.split())
    assert should_trigger_prompts(text, word_count, buffer)


def test_should_trigger_prompts_rate_limit():
    """Test rate limiting"""
    buffer = RollingBuffer()
    buffer.prompts_in_last_minute = 6  # At limit
    
    long_text = " ".join(["word"] * 35)
    assert not should_trigger_prompts(long_text, 35, buffer)


def test_buffer_context_string():
    """Test context string generation"""
    buffer = RollingBuffer()
    buffer.append("doctor", "How are you feeling?")
    buffer.append("patient", "I'm feeling better.")
    
    context = buffer.to_context_string()
    assert "DOCTOR: How are you feeling?" in context
    assert "PATIENT: I'm feeling better." in context
```

---

### 15. README.md
```markdown
# Windows Telehealth Assistant - Backend

FastAPI backend for real-time medical transcription and AI assistance.

## Features

- WebSocket gateway for audio streaming
- Deepgram Nova-2 Medical speech-to-text
- AWS Comprehend Medical entity extraction
- OpenAI-powered contextual question generation
- JWT authentication
- Session management (doctor + patient roles)
- Rolling conversation buffer

## Setup

### Prerequisites

- Python 3.11+
- API keys for: Deepgram, OpenAI, AWS Comprehend Medical

### Installation

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment variables
cp .env.example .env
# Edit .env with your API keys
```

### Run Locally

```bash
# Development mode (auto-reload)
python -m app.main

# Or with uvicorn directly
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Run Tests

```bash
pytest tests/ -v --cov=app
```

### Docker

```bash
# Build image
docker build -t telehealth-backend .

# Run container
docker run -p 8000:8000 --env-file .env telehealth-backend
```

## API Endpoints

### WebSocket

- `ws://localhost:8000/ws/session` - Main WebSocket endpoint

### HTTP

- `GET /health` - Health check

## Message Format

See `04_data_contracts.md` for complete message schemas.

## Architecture

See `03_architecture.md` for system design.

## License

Proprietary
```

---

This completes the backend implementation with:
✅ Glossary extraction (AWS Comprehend + OpenAI definitions)
✅ Prompt generation (OpenAI GPT-4o-mini)
✅ Comprehensive unit tests
✅ Dockerfile for deployment
✅ Environment configuration
✅ Complete documentation
