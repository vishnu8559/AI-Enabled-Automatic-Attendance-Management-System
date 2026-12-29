# 🧠 AI Attendance Tracking System

<p align="center">
  <img src="./assets/hero.svg" alt="AI Attendance hero" width="100%">
</p>

> A colorful beginner-to-advanced guide for the React + Spring Boot + PostgreSQL + Redis + Python AI attendance project.

---

## 🎯 What Is This Project?

This project lets:

- **Students** register, submit a face, scan a rotating QR, and view attendance.
- **Faculty** approve students, start attendance sessions, display QR, and view live attendance.
- **Admin** manage users and reports.
- **System** prevent proxy attendance using short-lived QR codes and face verification.

The system does **not** use one large backend. It uses:

1. **Student Service** - Spring Boot
2. **Faculty Service** - Spring Boot
3. **QR/Redis Service** - Spring Boot
4. **Python Face/AI Model Service** - Python/FastAPI

React Student and React Faculty/Admin are frontend applications.

---

# 🟢 Level 1 — Explain It Like a First Timer

## The simple story

Imagine a classroom:

1. A student registers.
2. Faculty checks the student's face/photo and approves the account.
3. Faculty starts attendance.
4. Faculty screen shows a QR code that changes every 2 seconds.
5. Student scans the QR.
6. Student also shows a live face.
7. System checks QR + face.
8. If valid, attendance becomes `PRESENT`.

The QR changes fast so a screenshot cannot be shared easily.

The face check prevents another person from using the student's account.

## Three simple questions

### Why do we need microservices?

Different parts have different jobs:

- Student work: registration, profile, history
- Faculty work: approval, session, reports
- QR work: rotating QR and Redis
- AI work: face model and embeddings

Separate services allow each area to be developed, deployed, scaled, and monitored independently.

### Why not put everything in one Spring Boot app?

One app is simpler at the beginning, but all features share one deployment and one failure area. The requested design separates the three business areas plus Python AI.

### Why is Python separate?

Python is better for computer vision and AI libraries. Spring Boot remains the main business/API platform. Python only performs model inference.

---

# 🟡 Level 2 — Big Picture

<p align="center">
  <img src="./assets/architecture.svg" alt="Animated microservice architecture" width="100%">
</p>

> Yellow dots represent requests moving between services. The animation is visible in a Markdown preview that supports animated SVG.

## What each frontend does

### React Student App

- Registration
- Face capture
- Login
- Approval status
- QR camera scanner
- Face verification
- Attendance history

It calls **Student Service only**.

### React Faculty/Admin App

- Faculty/Admin login
- Pending approval queue
- Approve/reject
- Start/end session
- QR display
- Live attendance
- Reports

It calls **Faculty Service only**.

## What each backend service does

| Service | Main responsibility | Direct database | Direct Redis |
|---|---|---|---|
| Student Service | Student account, profile, face request, attendance history | `student_service` schema | No |
| Faculty Service | Faculty/Admin account, approval, session, reports | `faculty_service` schema | No |
| QR/Redis Service | QR generation, validation, TTL, verification state | `qr_service` schema | Yes |
| Python Face/AI | Face detection, embedding, liveness, similarity | No application DB | No |

---

# 🟠 Level 3 — Basic Request Flow

<p align="center">
  <img src="./assets/workflow.svg" alt="Animated attendance workflow" width="100%">
</p>

## Student onboarding

```mermaid
sequenceDiagram
    actor Student
    participant ReactStudent as React Student
    participant StudentSvc as Student Service
    participant PythonAI as Python Face/AI
    participant FacultySvc as Faculty Service
    actor Faculty

    Student->>ReactStudent: Enter details + capture face
    ReactStudent->>StudentSvc: POST register
    StudentSvc->>PythonAI: Extract embedding
    PythonAI-->>StudentSvc: embedding + model version
    StudentSvc-->>ReactStudent: PENDING
    Faculty->>ReactStudent: Open approval queue
    ReactStudent->>FacultySvc: GET pending students
    FacultySvc->>StudentSvc: GET pending profile
    StudentSvc-->>FacultySvc: profile + face reference
    FacultySvc-->>ReactStudent: pending list
    Faculty->>ReactStudent: Approve
    ReactStudent->>FacultySvc: POST approve
    FacultySvc->>StudentSvc: update APPROVED
    StudentSvc-->>FacultySvc: APPROVED
```

## Why face embedding is used

A face image is large and sensitive. The Python service converts a face image into a numeric vector called an **embedding**.

Example concept:

```text
Face image -> Python model -> [0.12, -0.44, 0.87, ...]
```

The embedding represents facial features. Student Service stores the embedding and compares a new live embedding with the stored one.

The Python service should not write student accounts or attendance records.

---

# 🔵 Level 4 — QR + Redis Flow

## Why QR rotates

At `t = 0s`, QR #1 is issued.

At `t = 2s`, QR #2 is issued.

At `t = 4s`, QR #3 is issued.

Each QR remains valid for 8 seconds.

This means a screenshot from a messaging app becomes useless quickly.

## QR lifecycle

```mermaid
flowchart LR
    A[Faculty starts session] --> B[Faculty Service]
    B --> C[QR/Redis Service]
    C --> D[Generate random nonce]
    D --> E[Sign payload with HMAC-SHA256]
    E --> F[Write qr_token nonce to Redis]
    F --> G[TTL = 8 seconds]
    G --> H[Return QR payload]
    H --> I[Faculty React displays QR]
    I --> J[Student scans]
    J --> K[Student Service]
    K --> L[QR/Redis validate]
    L --> M{Valid?}
    M -->|Yes| N[Continue face check]
    M -->|No| O[QR_EXPIRED / INVALID]
```

## Redis keys

### `qr_token:{nonce}`

```text
VALUE:
{
  "session_id": "uuid",
  "issued_at": "timestamp"
}

TTL: 8 seconds
```

### `face_ok:{student_id}`

```text
VALUE:
{
  "confidence": 0.89,
  "verified_at": "timestamp"
}

TTL: 60 seconds
```

### `pending_face:{student_id}:{session_id}`

```text
VALUE:
{
  "qr_verified_at": "timestamp"
}

TTL: 60 seconds
```

The QR/Redis Service is the **only service** that directly writes QR Redis keys.

---

# 🟣 Level 5 — Three Attendance Paths

## Path A — Face before QR

```mermaid
sequenceDiagram
    actor Student
    participant React as React Student
    participant StudentSvc as Student Service
    participant PythonAI as Python Face/AI
    participant QRSvc as QR/Redis Service

    Student->>React: Verify face
    React->>StudentSvc: POST face verify
    StudentSvc->>PythonAI: extract embedding
    PythonAI-->>StudentSvc: embedding
    StudentSvc->>StudentSvc: compare stored embedding
    StudentSvc->>QRSvc: store face_ok token
    QRSvc-->>StudentSvc: stored
    Student->>React: Scan QR
    React->>StudentSvc: POST scan-qr
    StudentSvc->>QRSvc: validate QR
    QRSvc-->>StudentSvc: valid
    StudentSvc->>StudentSvc: write PRESENT
```

## Path B — QR before face

1. Student scans QR.
2. Student Service validates QR through QR/Redis Service.
3. Student Service writes `PENDING_FACE`.
4. QR/Redis Service stores pending-face state.
5. Student completes face verification.
6. Student Service updates attendance to `PRESENT`.

## Path C — QR and face together

1. React sends QR payload and live face frame.
2. Student Service validates QR through QR/Redis Service.
3. Student Service calls Python Face/AI.
4. Python returns embedding/confidence/liveness.
5. Student Service compares stored embedding.
6. Student Service writes `PRESENT`.

---

# 🔴 Level 6 — Database and Data Ownership

## PostgreSQL schema-per-service

Initial setup:

```text
PostgreSQL server
├── student_service schema
├── faculty_service schema
└── qr_service schema
```

Each Spring Boot service:

- Has its own Flyway migrations
- Uses a restricted database user
- Writes only to its own schema
- Uses IDs for cross-service references

## Student Service tables

- `student_users`
- `student_profiles`
- `student_face_embeddings`
- `student_attendance_records`
- `student_face_verification_events`

## Faculty Service tables

- `faculty_users`
- `faculty_profiles`
- `student_approval_decisions`
- `attendance_sessions`
- `session_faculty_assignments`

## QR/Redis Service tables

- `qr_issues`
- `qr_validation_events`
- `qr_session_links`

## Cross-service references

Use IDs, not foreign keys across schemas:

```text
student_id
faculty_id
session_id
approval_decision_id
```

Later, separate PostgreSQL databases can be introduced.

---

# ⚫ Level 7 — API Boundaries

## Student Service APIs

```text
POST /api/student/auth/register
POST /api/student/auth/login
POST /api/student/profile
POST /api/student/face/enroll
POST /api/student/face/verify
POST /api/student/attendance/scan-qr
POST /api/student/attendance/mark
GET  /api/student/attendance/history
GET  /api/student/approval/status
```

## Faculty Service APIs

```text
POST /api/faculty/auth/login
GET  /api/faculty/students/pending
POST /api/faculty/students/{student_id}/approve
POST /api/faculty/students/{student_id}/reject
POST /api/faculty/sessions/start
POST /api/faculty/sessions/{session_id}/end
GET  /api/faculty/sessions/{session_id}/attendance
GET  /api/faculty/reports
```

## QR/Redis internal APIs

```text
POST /internal/qr/sessions/{session_id}/activate
POST /internal/qr/sessions/{session_id}/deactivate
GET  /internal/qr/sessions/{session_id}/current
POST /internal/qr/validate
POST /internal/qr/face-ok
GET  /internal/qr/face-ok/{student_id}
POST /internal/qr/pending-face
GET  /internal/qr/pending-face/{student_id}/{session_id}
```

## Python internal APIs

```text
POST /internal/face/enroll
POST /internal/face/verify
POST /internal/face/liveness
```

Browser clients must not call Python or QR internal endpoints directly.

---

# 🛡️ Level 8 — Security and Failure Handling

## Security

- JWT authentication in Student and Faculty services
- RBAC for Student, Faculty, Admin
- Service-to-service authentication/mTLS
- HMAC-SHA256 QR signature
- TLS for browser/API traffic
- Redis server TTL
- Rate limits
- Encrypted raw registration images
- Embeddings stored instead of raw images for normal verification
- Model version saved with embeddings

## Idempotency

One student should be marked present only once per session.

Use:

```text
UNIQUE(session_id, student_id)
```

Also use an idempotency key for attendance writes, especially for retries.

## Failure behavior

| Failure | Behavior |
|---|---|
| Redis unavailable | Fail closed for QR validation and face-ok tokens |
| Python AI unavailable | Return explicit `503`; do not mark present |
| QR expired | Return `QR_EXPIRED` |
| QR invalid signature | Return `QR_INVALID` |
| Student unapproved | Block attendance |
| Face mismatch | Return `FACE_MISMATCH`; do not mark present |
| Duplicate attendance | Return existing record or idempotent success |

---

# 🚀 Level 9 — Starting the Backend

## Spring Initializr projects

Create three separate Maven/Java projects:

```text
student-service
faculty-service
qr-redis-service
```

Use:

- Java 21
- Spring Boot 3.x
- Maven
- Spring Web
- Spring Security
- Spring Data JPA
- PostgreSQL Driver
- Flyway
- Validation
- OAuth2 Resource Server
- Actuator
- Lombok
- SpringDoc OpenAPI, optional

QR/Redis Service additionally uses:

- Spring Data Redis

## Python project

Create separately:

```text
python-face-service
```

Use:

- Python 3.11+
- FastAPI
- Uvicorn
- NumPy
- OpenCV
- Pillow
- InsightFace/ArcFace or dlib/face_recognition
- Pydantic

## Suggested folder structure

```text
attend_backend/
├── student-service/
├── faculty-service/
├── qr-redis-service/
├── python-face-service/
├── react-student/
├── react-faculty/
└── docs/
    ├── 29dec_backend.md
    ├── 29dec_fullproject.md
    ├── project_visual_guide.md
    └── assets/
        ├── hero.svg
        ├── architecture.svg
        └── workflow.svg
```

---

# 🧭 Level 10 — Build Order

## Recommended order

1. **QR/Redis Service**
   - Redis connection
   - Generate nonce
   - Sign payload
   - Store Redis key with 8-second TTL
   - Validate QR
2. **Student Service**
   - Student registration/login
   - Student profile
   - PostgreSQL schema
   - QR validation call
   - Attendance history
3. **Python Face/AI Service**
   - Face detection
   - Embedding endpoint
   - Model version
   - Liveness endpoint
4. **Student + Python integration**
   - Face enrollment
   - Face verification
   - Stored embedding comparison
5. **Faculty Service**
   - Faculty/Admin login
   - Pending approval queue
   - Approve/reject
   - Session start/end
   - Reports
6. **React apps**
   - Student registration/face/QR/history
   - Faculty approval/session/QR dashboard
7. **Hardening**
   - Idempotency
   - Circuit breakers
   - Monitoring
   - Load testing
   - Security review

---

# 📚 Reference Documents

- [Full Project Specification](./29dec_fullproject.md)
- [Backend Microservices Guide](./29dec_backend.md)

These documents contain the detailed API, database, service, and workflow specifications. This visual guide is the beginner-to-advanced explanation layer.
