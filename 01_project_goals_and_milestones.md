# Windows Telehealth Assistant - Project Goals & Milestones

## 1. Project Goals

Based on the FRD and TDD/TIG documents, the Windows Telehealth Assistant has the following high-level goals:

### Goal 1: **Empower Patient Comprehension**
Enable patients to better understand medical terminology and explanations during telehealth visits through:
- Real-time transcription with clear speaker attribution
- Simple-language definitions for complex medical terms
- AI-generated follow-up questions to improve patient engagement

### Goal 2: **Non-Intrusive Doctor Experience**
Provide zero-distraction support for physicians:
- Ultra-minimal UI (system tray only)
- Low resource footprint (<5% CPU, <50MB RAM)
- No overlay or visual interference with clinical workflows

### Goal 3: **Universal Video Platform Compatibility**
Work seamlessly with all major telehealth platforms:
- Zoom, Microsoft Teams, Google Meet, WebEx
- Privacy Shield: Overlay invisible during screen sharing
- No platform-specific integrations required

### Goal 4: **High-Accuracy Medical Transcription**
Deliver professional-grade speech-to-text:
- 95%+ accuracy on medical terminology
- <500ms latency for partial transcripts
- <1500ms latency for final transcripts
- Support for complex medical terms (e.g., "Hydrochlorothiazide", "Atrial Fibrillation")

### Goal 5: **AI-Powered contextual Intelligence**
Enhance conversation quality through intelligent AI assistance:
- Automatic medical term identification and glossary lookup
- Context-aware follow-up question generation
- Triviality filtering (ignore greetings, confirmations, small talk)
- Rolling conversation context (15-turn buffer)

### Goal 6: **Privacy and Security Compliance**
Meet healthcare data protection standards:
- TLS 1.3 encryption for all audio transmission
- No audio storage (unless user opts to "save session")
- JWT-based authentication
- PHI-safe logging (no transcript or audio content in logs)
- HIPAA/GDPR compliance-ready architecture

### Goal 7: **Scalable Cloud Infrastructure**
Support large-scale deployment:
- Handle 5,000+ concurrent sessions
- Auto-scaling based on load
- Stateless backend design for horizontal scaling

### Goal 8: **Production-Ready User Experience**
Deliver polished, reliable software:
- Resizable, movable overlay with position persistence
- Click-through mode for non-intrusive use
- Exponential backoff reconnection logic
- Clear error messaging and status indicators

---

## 2. Milestones

This section breaks down the project into major milestones suitable for tracking in project management tools.

---

### **Milestone 1: Foundation & Architecture** (Weeks 1-2)
**Goal**: Establish project structure, development environment, and core architecture

**Deliverables**:
- ✅ Requirements analysis complete
- ✅ Implementation plan approved
- Backend project structure created
- Frontend WPF project structure created
- Development environment setup (Python venv, .NET 8 SDK)
- Third-party API accounts configured (Deepgram, OpenAI, AWS)
- CI/CD pipeline skeleton established

**Exit Criteria**:
- All developers can build and run empty backend + frontend projects
- GitHub Actions workflows execute successfully
- API keys configured in environment variables

---

### **Milestone 2: Core Audio Pipeline** (Weeks 3-4)
**Goal**: Implement complete audio capture → WebSocket → STT flow

**Deliverables**:
- WASAPI audio capture service (C#)
- WebSocket client service (C#)
- WebSocket gateway endpoint (Python FastAPI)
- Deepgram streaming client integration
- Binary audio forwarding (16kHz mono PCM)
- Basic transcript event handling

**Exit Criteria**:
- Patient can speak into microphone
- Audio streams to backend via WebSocket
- Backend forwards audio to Deepgram
- Transcripts return to client
- End-to-end latency < 1500ms

---

### **Milestone 3: Session & Role Management** (Week 5)
**Goal**: Implement multi-user session architecture with role-based behavior

**Deliverables**:
- Session management service (session creation, joining, validation)
- JWT authentication flow
- Role negotiation (doctor vs patient)
- Doctor app UI (minimal system tray)
- Patient app scaffold (full overlay window)
- Role-based permission enforcement

**Exit Criteria**:
- Two clients can join same session (1 doctor + 1 patient)
- Doctor app shows mic status only
- Patient app receives transcripts from both speakers
- Invalid roles/sessions rejected by server

---

### **Milestone 4: Patient Overlay UI** (Weeks 6-7)
**Goal**: Build full-featured patient overlay with dual-lane transcription

**Deliverables**:
- Overlay window with privacy shield (`WDA_EXCLUDEFROMCAPTURE`)
- Click-through mode (`WS_EX_TRANSPARENT`)
- Dual-lane transcript view (Patient | Doctor)
- Resizable and movable window
- Position persistence across app restarts
- Partial → final transcript animations

**Exit Criteria**:
- Overlay invisible during Zoom/Teams screen sharing
- Click-through mode allows interaction with apps underneath
- Dual lanes clearly display attributed speech
- Overlay survives app restart in same position

---

### **Milestone 5: AI Orchestrator & Glossary** (Week 8)
**Goal**: Implement medical term detection and simple-language explanations

**Deliverables**:
- Rolling context buffer (max 15 turns)
- AWS Comprehend Medical integration
- Medical term extraction from final transcripts
- Glossary definition lookup/generation
- Client-side term underlining
- Hover tooltip rendering

**Exit Criteria**:
- Medical terms automatically underlined in transcript
- Hover shows 5th-grade reading level definition
- Tooltip loads in <200ms
- Definitions accurate for common medical terminology

---

### **Milestone 6: AI Prompt Generation** (Week 9)
**Goal**: Implement contextual follow-up question suggestions

**Deliverables**:
- Trigger heuristics (silence detection, monologue length)
- Triviality filter (ignore greetings, confirmations)
- OpenAI GPT-4o-mini  integration
- Prompt generation from rolling buffer
- Client-side suggestion panel rendering
- Rate limiting (max 6 prompts/minute/session)

**Exit Criteria**:
- After meaningful doctor explanation, 1-3 questions appear
- Trivial speech generates no prompts
- Prompts contextually relevant to conversation
- False positive rate < 3%

---

### **Milestone 7: Testing & Quality Assurance** (Week 10)
**Goal**: Comprehensive testing across all components and platforms

**Deliverables**:
- Backend unit tests (>80% coverage)
- Frontend unit tests
- Integration tests (WebSocket flows, Deepgram, AWS, OpenAI)
- Performance tests (latency, CPU, RAM metrics)
- Privacy Shield tests (Zoom, Teams, Meet, WebEx)
- Security tests (JWT validation, role enforcement)

**Exit Criteria**:
- All automated tests passing
- Performance targets met (CPU <10%, RAM <300MB, latency <500ms)
- Overlay confirmed invisible across all tested platforms
- No critical or high-priority bugs open

---

### **Milestone 8: Deployment & Release** (Weeks 11-12)
**Goal**: Production deployment and user onboarding

**Deliverables**:
- Backend Docker image deployed to cloud (AWS/Azure)
- Frontend MSIX package signed and published
- Auto-update mechanism (ClickOnce)
- Monitoring and logging infrastructure
- User documentation
- Support/troubleshooting guides

**Exit Criteria**:
- Backend auto-scales under load
- Frontend installations succeed on Windows 10 & 11
- Telemetry data flowing to monitoring dashboards
- All release criteria from FRD met

---

## 3. Success Metrics

The project will be considered successful when:

| Metric | Target | Source |
|--------|--------|--------|
| **Transcription Accuracy** | ≥95% on medical terminology | FRD 3.2 |
| **Partial Transcript Latency** | ≤500ms (95th percentile) | FRD 3.2 |
| **Final Transcript Latency** | ≤1500ms (95th percentile) | FRD 3.2 |
| **Speaker Attribution Accuracy** | ≥95% | FRD 3.2 |
| **CPU Usage (Patient App)** | ≤10% average | FRD 4 |
| **CPU Usage (Doctor App)** | ≤5% average | FRD 4 |
| **RAM Usage (Patient App)** | ≤300MB | FRD 4 |
| **RAM Usage (Doctor App)** | ≤50MB | FRD 4 |
| **Glossary Tooltip Latency** | ≤200ms | FRD 3.4 |
| **AI Prompt False Positive Rate** | <3% | FRD 3.4 |
| **Backend Concurrency** | 5,000+ sessions | FRD 4 |
| **Privacy Shield Success** | 100% across Zoom/Teams/Meet/WebEx | FRD 3.3 |
| **Functional Test Pass Rate** | ≥95% | FRD 8 |

---

## 4. Risks & Mitigation

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Deepgram API changes/downtime | High | Low | Abstract STT behind interface; implement fallback provider |
| Windows API compatibility issues | Medium | Medium | Test on Windows 10 versions 21H1-22H2 and Windows 11 |
| HIPAA compliance gaps | High | Medium | Legal review before production; implement audit logging early |
| Third-party API costs exceed budget | Medium | Medium | Implement usage monitoring dashboards; set billing alerts |
| Privacy Shield bypass on new platforms | High | Low | Automated regression tests for each platform version update |
| Network latency impacts UX | Medium | Medium | Implement optimistic UI updates; progressive rendering |

---

This roadmap aligns with both the FRD functional requirements and TDD/TIG technical specifications.
