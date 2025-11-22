# Windows Telehealth Assistant - Task Breakdown

## Epic Structure

This document organizes all engineering work into **Epics → User Stories → Tasks** format suitable for Jira, Linear, or Azure DevOps.

---

## EPIC 1: Project Foundation

**Description**: Establish development environment, project structure, and CI/CD pipeline

---

### User Story 1.1: As a developer, I need a Python backend project structure
**Acceptance Criteria**:
- FastAPI project initialized with virtual environment
- Directory structure follows TDD/TIG design
- Requirements.txt includes all dependencies (FastAPI, Deepgram SDK, OpenAI, boto3, pytest)
- Can run `uvicorn app.main:app` and see health check endpoint

**Tasks**:
- [ ] `TASK-001`: Create backend directory structure (main.py, ws_gateway.py, models.py, etc.)
- [ ] `TASK-002`: Initialize Python venv and install FastAPI, uvicorn
- [ ] `TASK-003`: Add Deepgram SDK, OpenAI SDK, boto3 (AWS), pytest to requirements.txt
- [ ] `TASK-004`: Create basic FastAPI app with `/health` endpoint
- [ ] `TASK-005`: Add .gitignore for Python (venv/, __pycache__, .env)

**Dependencies**: None

---

### User Story 1.2: As a developer, I need a C# WPF project structure
**Acceptance Criteria**:
- .NET 8 WPF project created
- MVVM folder structure (Models, Views, ViewModels, Services)
- Can build and run empty window
- NAudio or CSCore NuGet package installed for WASAPI

**Tasks**:
- [ ] `TASK-006`: Create WPF .NET 8 project `WindowsTelehealthClient`
- [ ] `TASK-007`: Add folder structure (Services/, ViewModels/, Views/, Models/, Utils/)
- [ ] `TASK-008`: Install NuGet packages (CSCore for WASAPI, Newtonsoft.Json or System.Text.Json)
- [ ] `TASK-009`: Create App.xaml entry point
- [ ] `TASK-010`: Verify project builds and runs

**Dependencies**: None

---

### User Story 1.3: As a DevOps engineer, I need CI/CD pipelines
**Acceptance Criteria**:
- GitHub Actions workflow runs on push to main
- Backend: Lints, tests, builds Docker image
- Frontend: Builds, tests, packages MSIX
- Workflows complete in < 5 minutes

**Tasks**:
- [ ] `TASK-011`: Create `.github/workflows/backend.yml` with Python test + Docker build
- [ ] `TASK-012`: Create `.github/workflows/frontend.yml` with dotnet build + test
- [ ] `TASK-013`: Add pytest configuration and sample test
- [ ] `TASK-014`: Add xUnit test project for C# frontend
- [ ] `TASK-015`: Configure secrets for Docker registry, code signing

**Dependencies**: TASK-001-010

---

## EPIC 2: Audio Pipeline

**Description**: End-to-end audio capture, streaming, and transcription

---

### User Story 2.1: As a patient, I want the app to capture my microphone audio
**Acceptance Criteria**:
- App captures ONLY microphone (no loopback/speaker audio)
- Uses WASAPI Shared Mode
- Outputs 16kHz mono PCM
- Visual indicator shows audio levels in real-time
- Error message if microphone permissions denied

**Tasks**:
- [ ] `TASK-020`: Implement `AudioCaptureService.cs` using CSCore/NAudio WASAPI
- [ ] `TASK-021`: Configure capture for 16kHz, mono, 16-bit PCM
- [ ] `TASK-022`: Add microphone permission check and error handling
- [ ] `TASK-023`: Create real-time audio level indicator (RMS calculation)
- [ ] `TASK-024`: Add unit test for audio format validation
- [ ] `TASK-025`: Reject Stereo Mix or Virtual Audio Cable devices

**Dependencies**: TASK-006-010

---

### User Story 2.2: As a patient, I want audio sent to the backend in real-time
**Acceptance Criteria**:
- WebSocket connection established to backend
- Audio frames sent as binary messages
- Frame size: 320 samples (20ms chunks at 16kHz)
- Connection auto-reconnects on failure with exponential backoff

**Tasks**:
- [ ] `TASK-026`: Implement `WebSocketService.cs` with ClientWebSocket
- [ ] `TASK-027`: Add binary message sending for PCM frames
- [ ] `TASK-028`: Implement exponential backoff reconnection logic (max 5 attempts)
- [ ] `TASK-029`: Add connection state indicators (Connected/Reconnecting/Disconnected)
- [ ] `TASK-030`: Unit test for reconnection logic

**Dependencies**: TASK-020-025

---

### User Story 2.3: As the backend, I need to accept WebSocket audio streams
**Acceptance Criteria**:
- FastAPI WebSocket endpoint at `/ws/session`
- Accepts mixed traffic: JSON control messages + binary audio
- Can differentiate between message types
- Maintains per-client session state

**Tasks**:
- [ ] `TASK-031`: Create WebSocket endpoint in `ws_gateway.py`
- [ ] `TASK-032`: Implement message type detection (JSON vs binary)
- [ ] `TASK-033`: Create session state storage (dict or Redis for scale)
- [ ] `TASK-034`: Add WebSocket connection logging
- [ ] `TASK-035`: Integration test for WebSocket audio reception

**Dependencies**: TASK-001-005

---

### User Story 2.4: As the backend, I need to stream audio to Deepgram
**Acceptance Criteria**:
- Persistent WebSocket connection to Deepgram Nova-2 Medical
- Audio forwarded in real-time
- Handles partial and final transcript callbacks
- Returns transcripts to client via WebSocket

**Tasks**:
- [ ] `TASK-036`: Implement `DeepgramClient.py` with Deepgram SDK
- [ ] `TASK-037`: Configure model: `nova-2-medical`, `smart_format=true`, `punctuate=true`
- [ ] `TASK-038`: Handle partial transcript events
- [ ] `TASK-039`: Handle final transcript events
- [ ] `TASK-040`: Forward transcripts back to client via WebSocket
- [ ] `TASK-041`: Add retry logic for Deepgram connection failures
- [ ] `TASK-042`: Integration test with mock audio file

**Dependencies**: TASK-031-035

---

### User Story 2.5: As a patient, I want to see transcripts appear in real-time
**Acceptance Criteria**:
- Transcripts appear < 500ms after speaking (partial)
- Final transcripts replace partials < 1500ms
- No duplicate or missing text
- Smooth animation for partial → final transition

**Tasks**:
- [ ] `TASK-043`: Create `TranscriptViewModel.cs` with observable collection
- [ ] `TASK-044`: Handle transcript events from WebSocket
- [ ] `TASK-045`: Implement partial → final replacement logic
- [ ] `TASK-046`: Add fade-in animation for new transcripts
- [ ] `TASK-047`: Add unit tests for transcript aggregation logic

**Dependencies**: TASK-036-042

---

## EPIC 3: Session & Multi-User Support

**Description**: Session management, role-based access, doctor/patient differentiation

---

### User Story 3.1: As a patient or doctor, I need to join a shared session
**Acceptance Criteria**:
- Client sends session_id during WebSocket handshake
- Server validates session exists or creates new one
- Multiple clients can join same session
- Session allows 1 doctor + N patients

**Tasks**:
- [ ] `TASK-050`: Implement `SessionManager` class in `sessions.py`
- [ ] `TASK-051`: Add session creation and join logic
- [ ] `TASK-052`: Validate session capacity (1 doctor max)
- [ ] `TASK-053`: Return session metadata to client on successful join
- [ ] `TASK-054`: Unit test for session join scenarios

**Dependencies**: TASK-031-035

---

### User Story 3.2: As a user, I need JWT authentication for WebSocket connection
**Acceptance Criteria**:
- Client sends JWT token in initial config message
- Server validates token signature and expiration
- Invalid/expired tokens rejected with 401
- Token payload includes user_id and role

**Tasks**:
- [ ] `TASK-055`: Implement JWT generation in `security.py` (using PyJWT)
- [ ] `TASK-056`: Add JWT validation middleware for WebSocket handshake
- [ ] `TASK-057`: Extract user_id and role from token payload
- [ ] `TASK-058`: Return 401 error for invalid tokens
- [ ] `TASK-059`: Unit tests for JWT validation edge cases

**Dependencies**: TASK-050-054

---

### User Story 3.3: As the system, I need to enforce role-based UI  
**Acceptance Criteria**:
- Doctor mode: system tray only, no overlay
- Patient mode: full overlay with transcripts
- Role sent during session join
- Server enforces role permissions

**Tasks**:
- [ ] `TASK-060`: Add role field to config message schema
- [ ] `TASK-061`: Implement role validation on server (deny 2nd doctor)
- [ ] `TASK-062`: Create `DoctorTrayWindow.xaml` (minimal UI)
- [ ] `TASK-063`: Create `OverlayWindow.xaml` (patient full UI)
- [ ] `TASK-064`: Add role-based window selection on client startup
- [ ] `TASK-065`: Integration test for role enforcement

**Dependencies**: TASK-055-059

---

### User Story 3.4: As the system, I need speaker attribution for transcripts
**Acceptance Criteria**:
- Transcripts labeled as "doctor" or "patient"
- Attribution based on audio stream source (doctor client vs patient client)
- Misattribution < 5%

**Tasks**:
- [ ] `TASK-066`: Add speaker_role field to transcript event schema
- [ ] `TASK-067`: Tag audio frames with role in WebSocket gateway
- [ ] `TASK-068`: Pass role context to Deepgram stream
- [ ] `TASK-069`: Return speaker_role in transcript events
- [ ] `TASK-070`: Client renders transcripts in correct lane based on role

**Dependencies**: TASK-060-065

---

## EPIC 4: Patient Overlay UI

**Description**: Advanced Windows overlay with privacy shield and click-through

---

### User Story 4.1: As a patient, I want an overlay that's invisible during screen sharing
**Acceptance Criteria**:
- Overlay not visible in Zoom/Teams/Meet screen shares
- Uses `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)`
- Verified across all supported platforms
- Overlay still visible on local monitor

**Tasks**:
- [ ] `TASK-080`: Create `Win32Interop.cs` with P/Invoke for DisplayAffinity
- [ ] `TASK-081`: Call `SetWindowDisplayAffinity` in OverlayWindow constructor
- [ ] `TASK-082`: Manual test on Zoom screen share
- [ ] `TASK-083`: Manual test on Teams screen share
- [ ] `TASK-084`: Manual test on Google Meet screen share
- [ ] `TASK-085`: Document test procedure for QA

**Dependencies**: TASK-063

---

### User Story 4.2: As a patient, I want click-through mode for non-intrusive operation
**Acceptance Criteria**:
- Toggle button enables/disables click-through
- When enabled, clicks pass through overlay to apps underneath
- Tray icon updates to show "Locked" state
- Keyboard shortcut toggles mode (e.g., Ctrl+Shift+L)

**Tasks**:
- [ ] `TASK-086`: Add `WS_EX_TRANSPARENT` style toggle in Win32Interop
- [ ] `TASK-087`: Create toggle button in overlay UI
- [ ] `TASK-088`: Implement keyboard shortcut handler (Ctrl+Shift+L)
- [ ] `TASK-089`: Update tray icon based on lock state
- [ ] `TASK-090`: Persist click-through preference across app restarts

**Dependencies**: TASK-080-085

---

### User Story 4.3: As a patient, I want dual-lane transcript display
**Acceptance Criteria**:
- Two vertical columns: left (patient), right (doctor)
- Minimum 50px padding between lanes
- Both lanes scrollable
- Partial transcripts show typing indicator
- Final transcripts show complete text

**Tasks**:
- [ ] `TASK-091`: Design XAML layout for dual-lane (Grid with 2 columns)
- [ ] `TASK-092`: Create `TranscriptItemControl` for individual messages
- [ ] `TASK-093`: Add ScrollViewer for each lane
- [ ] `TASK-094`: Implement typing indicator animation for partials
- [ ] `TASK-095`: Style differences for partial vs final (opacity/color)
- [ ] `TASK-096`: Auto-scroll to bottom when new transcript arrives

**Dependencies**: TASK-043-047

---

### User Story 4.4: As a patient, I want to resize and move the overlay
**Acceptance Criteria**:
- Drag titlebar to move window
- Drag edges/corners to resize
- Snap to screen edges (within 20px)
- Position persists across app restarts
- Minimum size: 400x300px

**Tasks**:
- [ ] `TASK-097`: Enable window dragging via titlebar (MouseDown + DragMove)
- [ ] `TASK-098`: Add resize grips to window (ResizeMode="CanResizeWithGrip")
- [ ] `TASK-099`: Implement screen edge snapping logic
- [ ] `TASK-100`: Save window position to user settings file
- [ ] `TASK-101`: Restore window position on app startup
- [ ] `TASK-102`: Enforce minimum window size constraint

**Dependencies**: TASK-091-096

---

## EPIC 5: AI Glossary Integration

**Description**: Medical term detection and simple-language definitions

---

### User Story 5.1: As the backend, I need to extract medical terms from transcripts
**Acceptance Criteria**:
- AWS Comprehend Medical analyzes final transcripts
- Extracts entities: MEDICATION, CONDITION, PROCEDURE, ANATOMY
- Returns terms with confidence scores
- Batch processing for multiple terms in one transcript

**Tasks**:
- [ ] `TASK-110`: Implement `GlossaryService.py` with boto3 Comprehend Medical client
- [ ] `TASK-111`: Call `detect_entities_v2` API with final transcript text
- [ ] `TASK-112`: Filter entities by confidence score (>0.8)
- [ ] `TASK-113`: Map entity types to categories (MEDICATION, CONDITION, etc.)
- [ ] `TASK-114`: Handle API throttling and rate limits
- [ ] `TASK-115`: Unit test with sample medical text

**Dependencies**: TASK-036-042

---

### User Story 5.2: As the backend, I need to generate simple definitions
**Acceptance Criteria**:
- Definitions at 5th-grade reading level
- Maximum 30 words
- Cached to avoid repeated API calls
- Fallback to "Definition unavailable" if API fails

**Tasks**:
- [ ] `TASK-116`: Create definition cache (in-memory dict or Redis)
- [ ] `TASK-117`: Call OpenAI API to generate simple definition for detected terms
- [ ] `TASK-118`: Use system prompt: "Explain this medical term at a 5th-grade level in under 30 words"
- [ ] `TASK-119`: Store definitions in cache with expiration (24 hours)
- [ ] `TASK-120`: Return cached definition if available
- [ ] `TASK-121`: Unit test for cache hit/miss scenarios

**Dependencies**: TASK-110-115

---

### User Story 5.3: As a patient, I want medical terms underlined in the transcript
**Acceptance Criteria**:
- Medical terms have dashed underline style
- Underline color distinct from regular text
- Hover cursor changes to pointer
- No layout shift when underline applied

**Tasks**:
- [ ] `TASK-122`: Handle glossary_match events from server
- [ ] `TASK-123`: Apply `TextDecoration.Underline` to matched terms in transcript
- [ ] `TASK-124`: Store term→definition mapping in ViewModel
- [ ] `TASK-125`: Change cursor to Hand when hovering underlined term
- [ ] `TASK-126`: Add visual test for underline rendering

**Dependencies**: TASK-116-121

---

### User Story 5.4: As a patient, I want to see simple definitions on hover
**Acceptance Criteria**:
- Tooltip appears within 200ms of hover
- Shows term name + category + definition
- Tooltip auto-hides after 5 seconds or on mouse leave
- Never obstructs incoming transcript text

**Tasks**:
- [ ] `TASK-127`: Create `GlossaryTooltip` XAML component
- [ ] `TASK-128`: Position tooltip above or below term (smart positioning)
- [ ] `TASK-129`: Display term, category, and definition
- [ ] `TASK-130`: Add fade-in/fade-out animation
- [ ] `TASK-131`: Auto-hide timer (5 seconds)
- [ ] `TASK-132`: Integration test for tooltip rendering

**Dependencies**: TASK-122-126

---

## EPIC 6: AI Prompt Suggestions

**Description**: Context-aware follow-up question generation

---

### User Story 6.1: As the backend, I need a rolling conversation buffer
**Acceptance Criteria**:
- Stores last 15 conversational turns
- Schema: {role: "doctor"|"patient", text: "..."}
- FIFO eviction when buffer full
- Separate buffer per session

**Tasks**:
- [ ] `TASK-140`: Implement `RollingBuffer` class in `orchestrator.py`
- [ ] `TASK-141`: Use `collections.deque` with maxlen=15
- [ ] `TASK-142`: Append final transcripts to buffer
- [ ] `TASK-143`: Store buffers in session state (dict keyed by session_id)
- [ ] `TASK-144`: Unit test for FIFO eviction

**Dependencies**: TASK-050-054

---

### User Story 6.2: As the backend, I need heuristics to trigger prompt generation
**Acceptance Criteria**:
- Trigger on doctor's final transcripts only
- Ignore if transcript < 8 words (trivial)
- Trigger if transcript > 30 words (meaningful monologue)
- Trigger if contains keywords like "medication", "treatment", "diagnosis"
- Max 6 prompts per minute per session

**Tasks**:
- [ ] `TASK-145`: Implement triviality filter (word count, phatic phrases)
- [ ] `TASK-146`: Implement monologue  detection (> 30 words)
- [ ] `TASK-147`: Add keyword detection ("medication", "questions", etc.)
- [ ] `TASK-148`: Implement rate limiter (6/minute/session)
- [ ] `TASK-149`: Unit tests for trigger logic edge cases

**Dependencies**: TASK-140-144

---

### User Story 6.3: As the backend, I need to generate contextual questions via OpenAI
**Acceptance Criteria**:
- Prompt includes rolling buffer context
- Returns 1-3 follow-up questions
- Questions actionable and patient-friendly
- Response time < 2 seconds

**Tasks**:
- [ ] `TASK-150`: Implement `PromptGenerator` in `prompts.py`
- [ ] `TASK-151`: Construct OpenAI prompt from rolling buffer
- [ ] `TASK-152`: Call GPT-4o-mini with temperature=0.7, max_tokens=100
- [ ] `TASK-153`: Parse response into list of questions
- [ ] `TASK-154`: Handle API timeout/failure gracefully
- [ ] `TASK-155`: Unit test with mock OpenAI response

**Dependencies**: TASK-145-149

---

### User Story 6.4: As a patient, I want to see suggested questions
**Acceptance Criteria**:
- Suggestions appear in dedicated panel below transcripts
- Shows "Suggested Questions for Your Doctor" header
- 1-3 questions displayed as clickable buttons
- Clicking question copies to clipboard
- Panel auto-hides after 30 seconds

**Tasks**:
- [ ] `TASK-156`: Create `SuggestionPanel` XAML component
- [ ] `TASK-157`: Handle suggestion events from server
- [ ] `TASK-158`: Render questions as buttons
- [ ] `TASK-159`: Copy question to clipboard on click
- [ ] `TASK-160`: Add auto-hide timer (30 seconds)
- [ ] `TASK-161`: Show notification "Question copied to clipboard"

**Dependencies**: TASK-150-155

---

## EPIC 7: Testing & Quality Assurance

**Description**: Comprehensive testing across all components

---

### User Story 7.1: As a QA engineer, I need backend unit tests
**Acceptance Criteria**:
- >80% code coverage
- Tests for session management, JWT validation, rolling buffer, trigger logic
- Mock external APIs (Deepgram, OpenAI, AWS)
- All tests pass in < 30 seconds

**Tasks**:
- [ ] `TASK-170`: Write tests for `SessionManager` (join, capacity, validation)
- [ ] `TASK-171`: Write tests for JWT validation (valid, expired, invalid signature)
- [ ] `TASK-172`: Write tests for `RollingBuffer` (append, eviction, capacity)
- [ ] `TASK-173`: Write tests for trigger heuristics (trivial, monologue, keywords)
- [ ] `TASK-174`: Mock Deepgram/OpenAI/AWS responses using pytest fixtures
- [ ] `TASK-175`: Add coverage report to CI pipeline

**Dependencies**: All backend tasks

---

### User Story 7.2: As a QA engineer, I need frontend unit tests
**Acceptance Criteria**:
- Tests for ViewModels, audio service, WebSocket service
- Mock WebSocket connections
- Tests run in CI pipeline
- All tests pass

**Tasks**:
- [ ] `TASK-176`: Write tests for `TranscriptViewModel` (add, update, clear)
- [ ] `TASK-177`: Write tests for `AudioCaptureService` (start, stop, format validation)
- [ ] `TASK-178`: Write tests for `WebSocketService` (connect, send, reconnect)
- [ ] `TASK-179`: Mock audio devices and WebSocket connections
- [ ] `TASK-180`: Add xUnit test runner to CI pipeline

**Dependencies**: All frontend tasks

---

### User Story 7.3: As a QA engineer, I need integration tests
**Acceptance Criteria**:
- End-to-end audio → transcript flow
- Doctor + patient session join scenario
- Glossary extraction pipeline
- Prompt generation pipeline

**Tasks**:
- [ ] `TASK-181`: Write integration test for WebSocket audio streaming
- [ ] `TASK-182`: Write integration test for dual-session scenario
- [ ] `TASK-183`: Write integration test for glossary pipeline (Comprehend + OpenAI)
- [ ] `TASK-184`: Write integration test for prompt generation pipeline
- [ ] `TASK-185`: Use testcontainers for isolated backend testing

**Dependencies**: TASK-170-180

---

### User Story 7.4: As a QA engineer, I need performance tests
**Acceptance Criteria**:
- Latency tests confirm <500ms partial, <1500ms final
- CPU/RAM profiling under load
- Concurrent session load test (100 sessions)
- All metrics within FRD targets

**Tasks**:
- [ ] `TASK-186`: Measure STT latency with test audio files
- [ ] `TASK-187`: Profile patient app CPU/RAM usage (Windows Performance Monitor)
- [ ] `TASK-188`: Profile doctor app CPU/RAM usage
- [ ] `TASK-189`: Load test backend with Locust (100 concurrent WebSocket sessions)
- [ ] `TASK-190`: Document performance test results

**Dependencies**: All tasks

---

### User Story 7.5: As a QA engineer, I need Privacy Shield verification
**Acceptance Criteria**:
- Overlay confirmed invisible across Zoom, Teams, Meet, WebEx
- Test on Windows 10 and Windows 11
- Documented test procedure with screenshots

**Tasks**:
- [ ] `TASK-191`: Manual test on Zoom (record share, verify overlay not visible)
- [ ] `TASK-192`: Manual test on Teams
- [ ] `TASK-193`: Manual test on Google Meet (browser)
- [ ] `TASK-194`: Manual test on WebEx
- [ ] `TASK-195`: Repeat tests on Windows 11
- [ ] `TASK-196`: Document procedure with screenshots for regression testing

**Dependencies**: TASK-080-085

---

## EPIC 8: Deployment & DevOps

**Description**: Production deployment, monitoring, and updates

---

### User Story 8.1: As a DevOps engineer, I need a production backend deployment
**Acceptance Criteria**:
- Docker image built and pushed to registry
- Deployed to cloud (AWS ECS / Azure Container Apps)
- Auto-scaling enabled (CPU > 70%)
- Health checks configured
- Environment variables for API keys

**Tasks**:
- [ ] `TASK-200`: Create Dockerfile for FastAPI app
- [ ] `TASK-201`: Configure Docker build in CI pipeline
- [ ] `TASK-202`: Push image to Docker Hub / AWS ECR
- [ ] `TASK-203`: Deploy to AWS ECS or Azure Container Apps
- [ ] `TASK-204`: Configure auto-scaling rules
- [ ] `TASK-205`: Add health check endpoint and monitoring

**Dependencies**: All backend tasks

---

### User Story 8.2: As a DevOps engineer, I need frontend distribution
**Acceptance Criteria**:
- MSIX package created and code-signed
- Published to distribution channel (website / Microsoft Store)
- Auto-update mechanism functional
- Installation tested on Windows 10 & 11

**Tasks**:
- [ ] `TASK-206`: Create MSIX packaging project
- [ ] `TASK-207`: Configure code signing certificate
- [ ] `TASK-208`: Build and sign MSIX in CI pipeline
- [ ] `TASK-209`: Implement ClickOnce or Squirrel auto-update
- [ ] `TASK-210`: Test installation on Windows 10 (multiple versions)
- [ ] `TASK-211`: Test installation on Windows 11

**Dependencies**: All frontend tasks

---

### User Story 8.3: As a DevOps engineer, I need monitoring and logging
**Acceptance Criteria**:
- All logs sent to centralized logging (CloudWatch / Azure Monitor / ELK)
- Metrics: STT latency, AI latency, session duration, connection flaps
- Dashboards for real-time monitoring
- Alerts for critical errors

**Tasks**:
- [ ] `TASK-212`: Configure structured logging in backend (Python logging module)
- [ ] `TASK-213`: Ship logs to CloudWatch / Azure Monitor
- [ ] `TASK-214`: Create Grafana / CloudWatch dashboards
- [ ] `TASK-215`: Configure alerts (error rate, latency spikes)
- [ ] `TASK-216`: Add anonymized telemetry to frontend (optional, with user consent)

**Dependencies**: TASK-200-211

---

## EPIC 9: Documentation

**Description**: User documentation, developer guides, and support materials

---

### User Story 9.1: As a new developer, I need setup instructions
**Acceptance Criteria**:
- README with prerequisites, installation, running locally
- Architecture diagrams
- API documentation (OpenAPI for FastAPI)
- Code comments for complex logic

**Tasks**:
- [ ] `TASK-220`: Write comprehensive README.md for backend
- [ ] `TASK-221`: Write comprehensive README.md for frontend
- [ ] `TASK-222`: Generate OpenAPI docs from FastAPI
- [ ] `TASK-223`: Create architecture diagram (Mermaid or draw.io)
- [ ] `TASK-224`: Document data contracts and message schemas

**Dependencies**: All tasks

---

### User Story 9.2: As an end user, I need user documentation
**Acceptance Criteria**:
- Installation guide
- Quick start guide (join session, basic usage)
- Troubleshooting common issues
- Privacy and security FAQ

**Tasks**:
- [ ] `TASK-225`: Write user installation guide
- [ ] `TASK-226`: Write quick start tutorial with screenshots
- [ ] `TASK-227`: Write troubleshooting guide (mic permissions, connection issues)
- [ ] `TASK-228`: Write privacy and security FAQ (HIPAA compliance, data handling)

**Dependencies**: TASK-200-216

---

## Summary

**Total Epics**: 9  
**Total User Stories**: 27  
**Total Tasks**: 228

This task breakdown provides a complete implementation roadmap ready for import into project management tools.
