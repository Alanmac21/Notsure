# Windows Telehealth Assistant - Full Project Execution Blueprint

**Version:** 1.0  
**Date:** 2025-11-21  
**Status:** Ready for Development

---

## Executive Summary

This blueprint consolidates all planning, architecture, tasks, and code scaffolding for the **Windows Telehealth Assistant** - a dual-client desktop application that enhances telehealth consultations through real-time medical transcription, AI-powered glossary definitions, and contextual follow-up question suggestions.

**Core Innovation**: Privacy-preserving overlay UI that is invisible during screen sharing, supporting patients without disrupting physicians.

---

## 1. Project Objectives

### Primary Goals

1. **Empower Patient Comprehension** - Real-time transcription with medical term explanations
2. **Zero-Friction Doctor Experience** - System tray-only UI with <5% CPU footprint
3. **Universal Platform Compatibility** - Works with Zoom, Teams, Meet, WebEx
4. **Medical-Grade Accuracy** - 95%+ STT accuracy on medical terminology
5. **AI-Powered Intelligence** - Contextual prompts and glossary lookup
6. **Healthcare Compliance** - HIPAA/GDPR-ready architecture
7. **Production Scalability** - Support 5,000+ concurrent sessions
8. **Professional UX** - Polished, reliable Windows application

### Success Metrics

| Metric | Target |
|--------|--------|
| Transcription Accuracy | ≥95% on medical terms |
| Partial Transcript Latency (P95) | ≤500ms |
| Final Transcript Latency (P95) | ≤1500ms |
| Patient App CPU Usage | ≤10% |
| Doctor App CPU Usage | ≤5% |
| Privacy Shield Success Rate | 100% across platforms |
| Functional Test Pass Rate | ≥95% |

---

## 2. Technology Stack

### Backend
- **Framework**: Python FastAPI 0.104+
- **WebSocket**: Native FastAPI WebSocket support
- **STT**: Deepgram Nova-2 Medical
- **AI Glossary**: AWS Comprehend Medical + OpenAI GPT-4o-mini
- **AI Prompts**: OpenAI GPT-4o-mini
- **Authentication**: JWT (PyJWT)
- **Deployment**: Docker + AWS ECS / Azure Container Apps

### Frontend
- **Framework**: C# WPF (.NET 8)
- **Audio Capture**: CSCore (WASAPI)
- **WebSocket**: System.Net.WebSockets
- **Packaging**: MSIX + Code Signing
- **Auto-Update**: ClickOnce / Squirrel

### Infrastructure
- **CI/CD**: GitHub Actions
- **Logging**: Structured logging (structlog) → CloudWatch / Azure Monitor
- **Session Storage**: In-memory (Redis for scale)
- **Monitoring**: Grafana / CloudWatch Dashboards

---

## 3. Project Timeline

### Phase 1: Foundation (Weeks 1-2)
- Setup development environments
- Create project structures (backend + frontend)
- Configure CI/CD pipelines
- Obtain API keys (Deepgram, OpenAI, AWS)

**Deliverables**:
- Backend FastAPI skeleton running
- Frontend WPF project building
- GitHub Actions workflows executing

---

### Phase 2: Core Audio Pipeline (Weeks 3-4)
- Implement WASAPI audio capture (C#)
- Build WebSocket gateway (Python)
- Integrate Deepgram streaming
- End-to-end transcript flow

**Deliverables**:
- Audio streaming from mic → backend → Deepgram
- Transcripts returning to client
- Latency <1500ms verified

---

### Phase 3: Session Management (Week 5)
- Session creation/joining logic
- JWT authentication
- Role negotiation (doctor vs patient)
- Multi-user session support

**Deliverables**:
- 1 doctor + N patients can join session
- Role-based permissions enforced
- Doctor app (tray only) functional

---

### Phase 4: Patient Overlay UI (Weeks 6-7)
- Overlay window with Privacy Shield
- Click-through mode
- Dual-lane transcript rendering
- Position persistence

**Deliverables**:
- Overlay invisible during screen sharing (tested on Zoom/Teams)
- Dual lanes displaying attributed speech
- Resizable/movable overlay

---

### Phase 5: AI Glossary (Week 8)
- AWS Comprehend Medical integration
- OpenAI definition generation
- Term underlining in UI
- Hover tooltip rendering

**Deliverables**:
- Medical terms auto-detected and underlined
- Hover shows 5th-grade definitions
- Tooltip loads <200ms

---

### Phase 6: AI Prompts (Week 9)
- Rolling buffer implementation
- Trigger heuristics
- OpenAI prompt generation
- Suggestion panel UI

**Deliverables**:
- After meaningful doctor speech, 1-3 questions appear
- Rate limiting (6/min) enforced
- False positive rate <3%

---

### Phase 7: Testing & QA (Week 10)
- Backend unit tests (>80% coverage)
- Frontend unit tests
- Integration tests
- Performance testing
- Privacy Shield validation

**Deliverables**:
- All automated tests passing
- Performance targets met
- Platform compatibility verified

---

### Phase 8: Deployment (Weeks 11-12)
- Backend Docker deployment
- Frontend MSIX packaging
- Auto-update mechanism
- Monitoring dashboards

**Deliverables**:
- Production backend deployed and auto-scaling
- Frontend installer available
- Telemetry flowing to dashboards

---

## 4. Implementation Roadmap

### 4.1 Backend Architecture

**Core Components**:
1. **WebSocket Gateway** (`ws_gateway.py`) - Entry point, handles mixed binary/JSON traffic
2. **Session Manager** (`session.py`) - Multi-user session orchestration, role enforcement
3. **Security** (`security.py`) - JWT validation
4. **Deepgram Client** (`deepgram_client.py`) - STT streaming integration
5. **AI Orchestrator** (`orchestrator.py`) - Rolling buffer, trigger logic
6. **Glossary Service** (`glossary.py`) - AWS Comprehend + OpenAI definitions
7. **Prompt Generator** (`prompts.py`) - Contextual question generation

**Data Flow**:
```
Audio (Client) → WebSocket → Deepgram → Transcripts → Client (fast path)
                                      └→ Orchestrator → Glossary/Prompts → Client (AI path)
```

**See**: `05_backend_implementation.md` and `06_backend_part2.md` for complete code

---

### 4.2 Frontend Architecture

**Core Components**:
1. **AudioCaptureService** - WASAPI mic capture (16kHz mono PCM)
2. **WebSocketService** - Bi-directional communication with backend
3. **OverlayViewModel** - MVVM for patient UI
4. **DoctorViewModel** - MVVM for doctor tray
5. **Win32Interop** - Privacy Shield (`WDA_EXCLUDEFROMCAPTURE`) + Click-through

**UI Flow**:
```
Mic → AudioCapture → WebSocket → Backend
Backend → WebSocket → Event Handlers → ViewModel → UI Update
```

**See**: `07_frontend_implementation.md` for complete code

---

### 4.3 Data Contracts

All messages follow JSON schema with strong typing in both Python (Pydantic) and C#.

**Message Types**:
1. **ConfigMessage** (Client → Server) - Session join, auth
2. **TranscriptEvent** (Server → Client) - STT results (partial/final)
3. **GlossaryMatchEvent** (Server → Client) - Medical term definitions
4. **SuggestionEvent** (Server → Client) - AI-generated questions
5. **StatusEvent** (Bidirectional) - Connection status, errors

**See**: `04_data_contracts.md` for complete schemas

---

## 5. Task Breakdown

**Total Work**: 9 Epics → 27 User Stories → 228 Engineering Tasks

### Epic Summary
1. **Project Foundation** (15 tasks) - Setup, CI/CD
2. **Audio Pipeline** (23 tasks) - Capture, streaming, STT
3. **Session & Multi-User** (16 tasks) - Sessions, JWT, roles
4. **Patient Overlay UI** (23 tasks) - Privacy Shield, dual-lane, click-through
5. **AI Glossary** (21 tasks) - AWS Comprehend, definitions, UI
6. **AI Prompts** (22 tasks) - Buffer, triggers, OpenAI, UI
7. **Testing & QA** (26 tasks) - Unit, integration, performance
8. **Deployment** (17 tasks) - Docker, MSIX, monitoring
9. **Documentation** (9 tasks) - README, user guides

**See**: `02_task_breakdown.md` for complete task list

---

## 6. Critical Dependencies

### Third-Party APIs (Required Before Development)

| Service | Purpose | Cost Estimate |
|---------|---------|---------------|
| **Deepgram** | Medical-grade STT (Nova-2 Medical model) | ~$0.0125/min audio |
| **OpenAI** | Glossary definitions + prompt generation | ~$0.0001/request |
| **AWS Comprehend Medical** | Entity extraction | ~$0.01/100 chars |

**Action Required**: Obtain API keys and set up billing alerts

---

### Legal/Compliance (Required Before Production)

- [ ] Business Associate Agreements (BAAs) with Deepgram, OpenAI, AWS
- [ ] HIPAA compliance audit
- [ ] Privacy policy and terms of service
- [ ] PHI data retention policy
- [ ] Security incident response plan

---

## 7. Risk Management

| Risk | Impact | Mitigation |
|------|--------|------------|
| **API Cost Overruns** | High | Implement usage dashboards, billing alerts, rate limiting |
| **Third-Party API Changes** | Medium | Abstract behind interfaces, maintain fallback providers |
| **Windows API Compatibility** | Medium | Test on Windows 10 (21H1-22H2) and Windows 11 |
| **Privacy Shield Bypass** | High | Automated regression tests for each platform update |
| **HIPAA Non-Compliance** | Critical | Early legal review, implement audit logging from day 1 |
| **Performance Degradation** | Medium | Continuous performance monitoring, load testing in CI |

---

## 8. Quality Assurance

### Testing Strategy

#### Unit Tests
- **Backend**: >80% coverage (pytest + pytest-cov)
- **Frontend**: Service layer + ViewModels (xUnit)

#### Integration Tests
- WebSocket audio streaming flow
- Deepgram STT accuracy validation
- Glossary extraction pipeline
- Prompt generation pipeline

#### Performance Tests
- STT latency benchmarks (P50, P95, P99)
- CPU/RAM profiling under load
- Concurrent session load testing (100+ sessions)

#### Platform Tests
- Privacy Shield verification (Zoom, Teams, Meet, WebEx)
- Click-through mode validation
- Position persistence across app restarts

**See**: Implementation plan for complete test specifications

---

## 9. Deployment Strategy

### Backend Deployment

```
GitHub → Actions → Docker Build → Registry → ECS/Azure → Production
```

**Auto-Scaling**:
- Trigger: CPU >70% for 2 minutes
- Min instances: 2
- Max instances: 20

**Health Checks**:
- Endpoint: `/health`
- Interval: 30s
- Timeout: 3s

---

### Frontend Deployment

```
GitHub → Actions → .NET Build → MSIX Package → Code Sign → Distribute
```

**Distribution Channels**:
1. Direct download (website)
2. Microsoft Store (future)

**Auto-Update**:
- ClickOnce manifest hosted on CDN
- Check interval: Daily
- Background download + prompt

---

## 10. Monitoring & Observability

### Key Metrics

**Application Metrics**:
- STT latency (partial + final)
- AI API latency (Comprehend + OpenAI)
- WebSocket connection success rate
- Session duration distribution
- Glossary hit rate
- Prompt generation rate

**Infrastructure Metrics**:
- Backend CPU/RAM usage
- Request rate (WebSocket connections/sec)
- Error rate (4xx, 5xx)
- API quota consumption

**Client Metrics** (anonymized telemetry):
- App crashes
- Feature usage (glossary clicks, prompt clicks)
- Connection failures

---

### Alerting Rules

| Condition | Severity | Action |
|-----------|----------|--------|
| Error rate >5% for 5 min | Critical | Page on-call engineer |
| STT latency P95 >2s | High | Investigate Deepgram |
| Backend CPU >85% | Medium | Review auto-scaling |
| API quota >80% | High | Budget review |

---

## 11. Security Architecture

### Authentication Flow
1. User logs in → JWT token issued (24h expiry)
2. Client sends JWT in WebSocket config message
3. Server validates signature + expiration
4. Invalid token → 401 Unauthorized

### Data Protection

| Data Type | At Rest | In Transit | Retention |
|-----------|---------|------------|-----------|
| Audio streams | Not stored | TLS 1.3 | Ephemeral |
| Transcripts | Optional (user consent) | TLS 1.3 | User-controlled |
| Glossary defs | Cached (no PHI) | TLS 1.3 | 24 hours |
| Session metadata | In-memory/Redis | TLS 1.3 | Session duration |
| Logs | Encrypted | TLS 1.3 | 90 days |

### PHI-Safe Logging
```python
# WRONG
logger.info(f"Transcript: {text}")

# CORRECT
logger.info("transcript_processed", session_id=session_id, word_count=len(text.split()))
```

---

## 12. Developer Onboarding

### Prerequisites
- **Backend**: Python 3.11+, pip, virtualenv
- **Frontend**: .NET 8 SDK, Visual Studio 2022 or Rider
- **Tools**: Git, Docker Desktop, Postman (for API testing)

### Quick Start

#### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env with API keys
python -m app.main
```

#### Frontend
```bash
cd WindowsTelehealthClient
dotnet restore
dotnet build
dotnet run
```

**See**: `05_backend_implementation.md` and `07_frontend_implementation.md` for detailed setup

---

## 13. Documentation Deliverables

### For Developers
- [x] Implementation Plan with verification strategy
- [x] Architecture diagrams (Mermaid)
- [x] Data contracts (Python + C#)
- [x] Backend code scaffolding (8 core modules)
- [x] Frontend code scaffolding (Services, ViewModels, Views)
- [x] Unit test templates
- [ ] API documentation (OpenAPI/Swagger - auto-generated by FastAPI)
- [ ] Deployment runbook

### For End Users
- [ ] Installation guide (Windows 10/11)
- [ ] Quick start tutorial (join session, use overlay)
- [ ] Troubleshooting guide (mic permissions, connection issues)
- [ ] Privacy and security FAQ

### For QA
- [ ] Test plan with acceptance criteria
- [ ] Performance benchmark procedures
- [ ] Privacy Shield test protocol

---

## 14. Next Steps

### Immediate Actions (Week 1)

1. **Obtain API Access**
   - [ ] Sign up for Deepgram (Nova-2 Medical access)
   - [ ] Create OpenAI account (GPT-4o-mini access)
   - [ ] Setup AWS account (Comprehend Medical enabled)

2. **Setup Development Environment**
   - [ ] Clone repository
   - [ ] Create Python backend project from scaffolding
   - [ ] Create C# WPF project from scaffolding
   - [ ] Configure .env with API keys

3. **Verify Baseline**
   - [ ] Run backend health check (`/health` endpoint)
   - [ ] Build and run frontend empty window
   - [ ] Execute CI/CD workflows

4. **Begin Implementation**
   - Start with Epic 1 (Project Foundation)
   - Follow task breakdown in `02_task_breakdown.md`

---

## 15. Document Index

All planning and code artifacts are located in this repository:

| File | Description |
|------|-------------|
| `01_project_goals_and_milestones.md` | 8 milestones, success metrics, risks |
| `02_task_breakdown.md` | 9 epics, 27 stories, 228 tasks |
| `03_architecture.md` | System design, diagrams, flows |
| `04_data_contracts.md` | JSON schemas (Python + C#) |
| `05_backend_implementation.md` | FastAPI core modules (Part 1) |
| `06_backend_part2.md` | FastAPI glossary/prompts/tests (Part 2) |
| `07_frontend_implementation.md` | C# WPF complete scaffolding |
| `08_full_execution_blueprint.md` | This document |

---

## 16. Approval & Sign-Off

This blueprint is **ready for development** pending:

✅ FRD and TDD/TIG requirements analyzed  
✅ Architecture designed and documented  
✅ Tasks broken down into actionable units  
✅ Code scaffolding provided for backend and frontend  
✅ Data contracts specified in both languages  
✅ Testing and deployment strategies defined  

**Recommended Review Points**:
1. Implementation plan (`implementation_plan.md`) - Review proposed changes, API dependencies
2. Architecture diagrams (`03_architecture.md`) - Validate system design
3. Task breakdown (`02_task_breakdown.md`) - Confirm scope and effort estimates

---

## Conclusion

This blueprint provides everything needed to build the Windows Telehealth Assistant from requirements through production deployment. All code scaffolding, architecture patterns, and task breakdowns are production-ready and aligned with the FRD and TDD/TIG source documents.

**Estimated Development Time**: 8-12 weeks (2-3 full-time engineers)  
**Complexity**: High (real-time audio processing, AI integration, Windows overlay, multi-user coordination)  
**Confidence**: High (detailed planning, proven technologies, clear acceptance criteria)

---

**Document Version**: 1.0  
**Last Updated**: 2025-11-21  
**Status**: Ready for Development
