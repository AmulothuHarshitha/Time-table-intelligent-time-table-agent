# Intelligent Smart Campus Timetable Management System

> **Time Table Intelligent Agent** — Full-stack academic timetable intelligence, live faculty & facility availability tracking, conflict-validated class swapping, and Groq-powered RAG scheduling assistant.

[![Live Frontend](https://img.shields.io/badge/Live%20App-Render%20Static%20Site-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://smart-campus-timetable-ui.onrender.com)
[![Backend API](https://img.shields.io/badge/Backend%20API-Django%20REST-092E20?style=for-the-badge&logo=django&logoColor=white)](https://smart-campus-timetable-api.onrender.com/api/v1/health/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Groq](https://img.shields.io/badge/AI%20RAG-Groq%20LLM-F55036?style=for-the-badge)](https://groq.com/)

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Key Features](#2-key-features)
- [3. Technology Stack](#3-technology-stack)
- [4. System Architecture](#4-system-architecture)
- [5. Project Structure](#5-project-structure)
- [6. Live Deployment](#6-live-deployment)
- [7. Installation and Local Setup](#7-installation-and-local-setup)
- [8. Environment Variables](#8-environment-variables)
- [9. API Documentation](#9-api-documentation)
- [10. Database Information](#10-database-information)
- [11. Timetable Validation and Testing](#11-timetable-validation-and-testing)
- [12. Screenshots](#12-screenshots)
- [13. Future Enhancements](#13-future-enhancements)
- [14. Limitations](#14-limitations)
- [15. Contributors](#15-contributors)
- [16. License](#16-license)

---

## 1. Project Overview

**Intelligent Smart Campus Timetable Management System** (**Time Table Intelligent Agent**) is a full-stack academic scheduling and availability tracking platform built for multi-department university operations (modeled on VFSTR departments including `AIML`, `CS`, `DS`, `CSBS`, `IOT`, `BS(DS)`, `MSC(DS)`, and `M.TECH`).

### Problem Solved
In university departments managing dozens of student cohorts, hundreds of faculty members, and shared classrooms and computing laboratories, timetable data typically lives in static spreadsheets. Answering operational questions—such as which room is unoccupied right now, which faculty member is free to cover an absent colleague's lecture, or whether swapping two classes introduces a double-booking—requires manual cross-referencing and frequently leads to scheduling clashes.

### Objectives & Target Users
- **Academic Administrators & Timetable Coordinators:** Validate and manage Same-Class Period Swaps, Cross-Class Faculty Swaps, class cancellations, room reallocations, and faculty substitutions while auditing overlap conflicts and governance logs.
- **Department Heads & Faculty Members:** Inspect weekly teaching schedules, check real-time period-wise availability, and find common free slots across instructors.
- **Students & Staff:** View section-wise, faculty-wise, and room/lab-wise weekly timetable matrices and query schedule facts via the natural-language Campus AI assistant.

---

## 2. Key Features

### Implemented Features

- **Live Campus Availability Dashboard:** Evaluates current working-hour status (`08:15 AM – 04:05 PM`, Monday–Saturday), official break windows (`09:55–10:10 AM` Morning Break and `12:40–01:40 PM` Lunch Break), off-hours state, live classroom/lab/faculty counts, ready-to-use unoccupied classrooms, and ongoing classes.
- **Complete Faculty Directory & Department Grouping:** Displays all faculty records from the backend (`GET /api/v1/faculty/all/`), grouped by department with per-department counts, department dropdown filtering, and instant search across name, department, designation, and faculty code.
- **Period-Wise Faculty Availability Checking:** Evaluates every active instructor as `Available` or `Occupied` for any selected day and academic period (`Period 1` through `Period 8`), reflecting active swaps, substitutions, and cancellations.
- **Period-Wise Classroom & Laboratory Tracking:** Tracks `Occupied` and `Unoccupied` status across classrooms and computing laboratories with room capacity, assigned class/subject/faculty evidence, and maintenance block support (`ResourceBlock`).
- **Multi-View Timetable Matrix:**
  - **Cohort / Section View:** Weekly Monday–Saturday grid per academic section.
  - **Faculty-Wise View:** Searchable instructor filter, department filter, matched-count badge, clickable faculty chips, and weekly schedule grid.
  - **Room / Lab-Wise View:** Weekly allocation grid per classroom or laboratory.
- **Leave & Swap Manager:**
  - **Same-Class Period Swap:** Interactive visual period selector within a section on a target date with real-time overlap validation and exchanged-duty preview.
  - **Cross-Class Faculty Swap:** Searchable **Teacher 1** and **Teacher 2** selectors with scheduled class counts, an **"Only teachers with classes"** toggle (highlighting scheduled vs. unscheduled faculty), an optional swap-date weekday filter, `[Day] HH:MM–HH:MM | Section | Subject (Rm ...)` session dropdowns, and graceful handling for faculty with zero scheduled classes.
  - **Schedule Exceptions & Substitution Engine:** Supports `CANCEL`, `SUBSTITUTE`, `RESCHEDULE`, and `RESOURCE_CHANGE` exceptions, eligible substitute ranking (`Same Subject Specialist`, `Same Class Faculty`, `Other Eligible Faculty`), and enforcement of the 4th-year exclusive faculty restriction.
- **Timetable Clash Detection & Audit Trail:** Scans active timetable entries using half-open interval overlap (`Start1 < End2 AND Start2 < End1`) across `FACULTY_CLASH`, `CLASSROOM_CLASH`, `LAB_CLASH`, and `SECTION_CLASH`, allows marking clashes `RESOLVED`, and records actions in `AuditLog`.
- **Groq-Powered RAG Campus AI Assistant:** Retrieves verified records from Django models (`TimetableRAGService.retrieve_context`) and synthesizes grounded answers via the Groq SDK (`GROQ_API_KEY`, configurable `GROQ_MODEL` defaulting to `qwen/qwen3.8-27b`), automatically falling back to the deterministic engine (`AIAssistantService`) if no API key is configured or if a Groq request fails.

### Planned / Not Yet Implemented Features

- User login, registration, and role-based access control endpoints (`JWTAuthentication` is configured in `REST_FRAMEWORK`, while API views currently allow unauthenticated access).
- Persistent cloud database / managed PostgreSQL or MySQL deployment (production currently runs on SQLite within Render's ephemeral filesystem).
- Automated end-to-end timetable generation solver (current scheduling focuses on common free-slot search, classroom recommendations, swap validation, and clash detection on imported Version 7 timetable data).

---

## 3. Technology Stack

| Layer | Technologies & Verified Versions |
| --- | --- |
| **Frontend** | React `^18.3.1`, React DOM `^18.3.1`, Vite `^5.4.10`, Tailwind CSS `^3.4.14`, PostCSS `^8.4.47`, Autoprefixer `^10.4.20`, Lucide React `^0.453.0` |
| **Backend** | Python `3.11.9` (Render runtime), Django `>=5.1.0`, Django REST Framework `>=3.15.0`, `django-cors-headers >=4.3.0`, `djangorestframework-simplejwt >=5.3.0`, Gunicorn `>=22.0.0`, Celery `>=5.4.0` & Redis `>=5.0.0` (listed in `requirements.txt`) |
| **Database** | SQLite 3 (`db.sqlite3` default); optional MySQL `8.4` backend support via `DB_ENGINE=mysql` |
| **AI / LLM Integration** | Groq Python SDK `>=1.7.0`, Groq model `qwen/qwen3.8-27b` (configurable via `GROQ_MODEL`), deterministic rule-based fallback (`AIAssistantService`) |
| **Deployment & Hosting** | Render Web Service (Python backend), Render Static Site (Vite React SPA with `/* -> /index.html` rewrite), Blueprint config via root `render.yaml` |
| **Development Tools** | Git, npm, Vite dev proxy (`/api` → `http://localhost:8000`), Docker & Docker Compose (`backend/Dockerfile`, `docker-compose.yml`), `pytest >=8.0.0`, `pytest-django >=4.8.0` |

---

## 4. System Architecture

The application follows a decoupled client–server architecture deployed across two Render services:

1. **Client Browser → React SPA (Render Static Site):** The React application builds statically with `VITE_API_BASE_URL` baked in via `frontend/src/api.js` (`apiUrl()`), sending REST requests over HTTPS to the Django backend.
2. **Django REST API (Render Web Service / Gunicorn):** Handles availability evaluation, timetable matrix queries, swap and substitution validation, clash detection, health checks, and AI RAG orchestration, enforcing strict `CORS_ALLOWED_ORIGINS` for the deployed frontend origin.
3. **Database Layer (`db.sqlite3`):** Django ORM queries pre-seeded academic, faculty, resource, timetable, exception, swap, clash, and audit tables.
4. **Groq LLM Integration:** For `/api/v1/assistant/query/`, `TimetableRAGService` first queries the SQLite database for grounded context documents, then calls Groq's Chat Completions API using `GROQ_API_KEY` (falling back seamlessly to `AIAssistantService` if unavailable).

```mermaid
flowchart TB
    U["User (Admin / Faculty / Student Browser)"] --> FE["React 18 + Vite SPA<br/>(Render Static Site)"]
    FE -->|"HTTPS REST API + CORS<br/>(VITE_API_BASE_URL)"| BE["Django 5.1 + DRF + Gunicorn<br/>(Render Python Web Service)"]
    BE -->|"Django ORM Read / Write"| DB[("SQLite Database<br/>(db.sqlite3)")]
    BE -->|"1. Grounded Context Retrieval"| DB
    BE -->|"2. Chat Completions API<br/>(GROQ_API_KEY)"| GROQ["Groq Cloud LLM<br/>(qwen/qwen3.8-27b)"]
    GROQ -->|"Grounded Natural-Language Reply"| BE
```

---

## 5. Project Structure

```text
Time-table-intelligent-time-table-agent/
├── render.yaml                                      # Root Render Blueprint (backend Web Service + frontend Static Site)
├── screenshots/                                     # Live application screenshots used in README
│   ├── dashboard.png
│   ├── faculty-directory.png
│   ├── timetable-matrix.png
│   └── class-swap.png
└── Time-table--intelligent-time-table-agent--main/
    ├── .env.example                                 # Sample Groq environment variables
    ├── .gitignore                                   # Git ignore rules (.env, venv, node_modules, etc.)
    ├── SOURCE_TIMETABLE_METADATA.txt                # Source Excel workbook metadata (V7, w.e.f 17-08-2026)
    ├── docker-compose.yml                           # Local Docker setup (MySQL 8.4, Redis 7, Django backend)
    ├── render.yaml                                  # Original inner Render spec
    ├── backend/
    │   ├── Dockerfile                               # Backend container definition
    │   ├── manage.py                                # Django CLI entrypoint
    │   ├── requirements.txt                         # Python dependencies
    │   ├── schema.sql                               # MySQL schema reference
    │   ├── db.sqlite3                               # Pre-seeded SQLite database
    │   ├── config/
    │   │   ├── settings.py                          # Django settings (env-configurable CORS, DEBUG, SECRET_KEY, Groq)
    │   │   ├── urls.py                              # REST API routes (/api/v1/*) and root view
    │   │   ├── wsgi.py                              # WSGI entrypoint (config.wsgi:application)
    │   │   └── asgi.py                              # ASGI entrypoint
    │   └── apps/
    │       ├── api_views.py                         # REST API views (health, availability, timetables, swaps, clashes, AI)
    │       ├── academics/models.py                  # Department, AcademicTerm, AcademicSection, Subject
    │       ├── faculty/models.py                    # Faculty model
    │       ├── resources/models.py                  # Resource, ResourceBlock
    │       ├── timetables/models.py                 # TimetableVersion, TimetableEntry, ScheduleException, ClassSwap, TimetableClash, ImportBatch
    │       ├── audit/models.py                      # AuditLog model
    │       ├── availability/services.py             # Period definitions, break logic, live availability evaluation
    │       ├── scheduling/
    │       │   ├── services.py                      # Common free slots & classroom recommendations
    │       │   └── clash_service.py                 # Interval overlap clash scan, substitution & swap validation
    │       └── assistant/
    │           ├── rag_service.py                   # TimetableRAGService (DB retrieval + Groq LLM inference)
    │           └── services.py                      # Deterministic fallback assistant (AIAssistantService)
    ├── frontend/
    │   ├── .env.example                             # Frontend VITE_API_BASE_URL template
    │   ├── index.html                               # Vite HTML entry
    │   ├── package.json                             # Frontend dependencies & scripts
    │   ├── postcss.config.js                        # PostCSS config
    │   ├── tailwind.config.js                       # Tailwind CSS config
    │   ├── vite.config.js                           # Vite config with /api dev proxy
    │   └── src/
    │       ├── api.js                               # apiUrl() helper reading VITE_API_BASE_URL
    │       ├── main.jsx                             # ReactDOM entry
    │       ├── App.jsx                              # Tab navigation shell & persistent AI trigger
    │       ├── index.css                            # Tailwind base styles
    │       └── components/
    │           ├── Navbar.jsx                       # Top navigation bar
    │           ├── Dashboard.jsx                    # Live occupancy & overview cards
    │           ├── FacultyAvailability.jsx          # Slot availability + All Faculty Directory (grouped by dept)
    │           ├── ClassroomAvailability.jsx        # Period-wise classroom & laboratory tracker
    │           ├── TimetableViewer.jsx              # Cohort, Faculty-Wise & Room/Lab-Wise matrices
    │           ├── AdminDashboard.jsx               # Exceptions, Class Swaps, Substitutions, Clash Audit, Logs
    │           ├── AIAssistantModal.jsx             # Campus AI RAG modal
    │           └── AvailabilityInfoModal.jsx        # Dynamic availability explanation modal
    ├── data/                                        # Source CSV/JSON datasets & ETL normalization scripts
    └── docs/                                        # Data dictionary, import specification & Phase 1 report
```

---

## 6. Live Deployment

| Resource | URL |
| --- | --- |
| **Live Frontend (Render Static Site)** | https://smart-campus-timetable-ui.onrender.com |
| **Live Backend API (Render Web Service)** | https://smart-campus-timetable-api.onrender.com |
| **Backend Health Check** | https://smart-campus-timetable-api.onrender.com/api/v1/health/ |

### How Render Deployment Works
- Both services are managed via the root [`render.yaml`](render.yaml) Blueprint:
  - **`smart-campus-timetable-api`** runs `pip install -r requirements.txt && python manage.py migrate --noinput` from `Time-table--intelligent-time-table-agent--main/backend` and starts `gunicorn config.wsgi:application --bind 0.0.0.0:$PORT`.
  - **`smart-campus-timetable-ui`** runs `npm ci && npm run build` from `Time-table--intelligent-time-table-agent--main/frontend`, publishes `dist/`, rewrites `/*` to `/index.html` for SPA routing, and points `VITE_API_BASE_URL` to `https://smart-campus-timetable-api.onrender.com`.
  - Django's `CORS_ALLOWED_ORIGINS` is restricted to `https://smart-campus-timetable-ui.onrender.com`.

> **Note on Render Free Tier:** Free Render Web Services spin down after periods of inactivity. When waking from sleep, the **first API request can take ~30–60 seconds** before responding normally.

---

## 7. Installation and Local Setup

The commands below target **Windows**, **VS Code**, and **PowerShell** using the actual nested project folder (`Time-table--intelligent-time-table-agent--main`).

### Prerequisites
- **Python 3.10+** (Django `>=5.1.0` requires Python 3.10 or newer; Render uses `3.11.9`)
- **Node.js 18+** and **npm**
- **Git** and **VS Code**

### 1. Clone the Repository & Open in VS Code
```powershell
git clone https://github.com/AmulothuHarshitha/Time-table-intelligent-time-table-agent.git
cd Time-table-intelligent-time-table-agent
code .
```

### 2. Backend Setup (PowerShell)
```powershell
cd Time-table--intelligent-time-table-agent--main\backend

# Create and activate virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install Python dependencies
pip install -r requirements.txt

# Copy environment template and add your Groq API key if using LLM mode
Copy-Item ..\.env.example .env

# Run migrations (safe on pre-seeded db.sqlite3)
python manage.py migrate

# Start Django development server
python manage.py runserver 0.0.0.0:8000
```

### 3. Frontend Setup (New PowerShell Terminal)
```powershell
cd Time-table--intelligent-time-table-agent--main\frontend

# Install Node dependencies
npm install

# Optional: copy .env.example (keep VITE_API_BASE_URL empty to use Vite's /api proxy)
Copy-Item .env.example .env

# Start Vite development server
npm run dev
```

### Localhost URLs
- **Frontend (Vite):** `http://localhost:5173`
- **Backend API (Django):** `http://127.0.0.1:8000`
- **Health Check:** `http://127.0.0.1:8000/api/v1/health/`

---

## 8. Environment Variables

### Backend Variables (`backend/.env` or Render Environment)

| Variable | Required | Default / Example | Description |
| --- | --- | --- | --- |
| `GROQ_API_KEY` | Optional (Recommended) | `your_groq_api_key_here` | Groq API key for LLM RAG responses; falls back to deterministic engine if unset |
| `GROQ_MODEL` | Optional | `qwen/qwen3.8-27b` | Groq chat completion model ID |
| `GROQ_TIMEOUT` | Optional | `15.0` | Timeout in seconds for Groq API calls |
| `SECRET_KEY` | Yes in prod | Auto-generated on Render | Django cryptographic signing key |
| `DEBUG` | Optional | `True` locally / `False` on Render | Controls Django debug mode |
| `ALLOWED_HOSTS` | Optional | `*` (plus `RENDER_EXTERNAL_HOSTNAME`) | Comma-separated allowed hostnames |
| `CORS_ALLOWED_ORIGINS` | Yes in prod | `https://smart-campus-timetable-ui.onrender.com` | Comma-separated allowed frontend origins; sets `CSRF_TRUSTED_ORIGINS` |
| `CORS_ALLOW_ALL_ORIGINS` | Optional | `False` when `CORS_ALLOWED_ORIGINS` is set | Set `True` only for local dev |
| `PYTHON_VERSION` | Render | `3.11.9` | Python runtime version on Render |
| `DB_ENGINE` | Optional | `sqlite` | Set `mysql` to use `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` |

### Frontend Variables (`frontend/.env` or Render Static Site Environment)

| Variable | Required | Default / Example | Description |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | Yes in prod | `https://smart-campus-timetable-api.onrender.com` | Backend origin used by `frontend/src/api.js`; leave empty locally for Vite proxy |

### Example `.env.example` (Placeholder Values Only)
```dotenv
# Backend (.env)
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=qwen/qwen3.8-27b
DEBUG=True
SECRET_KEY=replace-with-a-secure-random-secret-key
CORS_ALLOWED_ORIGINS=http://localhost:5173

# Frontend (frontend/.env)
VITE_API_BASE_URL=
```

### Configuring `GROQ_API_KEY` Securely on Render
1. Open your backend service (`smart-campus-timetable-api`) in the **Render Dashboard**.
2. Go to **Environment** → **Environment Variables**.
3. Add or edit `GROQ_API_KEY` and paste your key directly into Render's secret field (never commit `.env` or hardcode keys in source files).
4. Save changes so Render restarts the backend with the updated variable.

---

## 9. API Documentation

All REST API endpoints are routed in [`backend/config/urls.py`](Time-table--intelligent-time-table-agent--main/backend/config/urls.py):

| HTTP Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/v1/health/` | Health check verifying SQLite connectivity, active record counts, and Groq readiness (`groq_configured` boolean only) |
| `GET` | `/api/v1/academics/departments/` | List all departments with section and faculty counts |
| `GET` | `/api/v1/timetables/periods/` | List standard academic periods (Periods 1–8) |
| `GET` | `/api/v1/faculty/all/` | Return all active faculty ordered by name, including `faculty_code` and `scheduled_classes_count` |
| `GET` | `/api/v1/resources/all/` | List all classrooms and laboratories with type and capacity |
| `GET` | `/api/v1/availability/live-dashboard/` | Real-time campus occupancy snapshot (working hours, breaks, classrooms, labs, faculty, ongoing classes) |
| `GET` | `/api/v1/availability/current/` | Immediate availability for one entity (`?type=faculty|resource&id=<uuid>`) |
| `GET` | `/api/v1/availability/faculty/` | Search faculty availability by `?day=`, `?period=`, `?department=`, `?name=` |
| `GET` | `/api/v1/availability/resources/` | Search classroom or lab availability by `?day=`, `?period=`, `?type=CLASSROOM|LABORATORY`, `?resource=` |
| `POST` | `/api/v1/scheduling/common-slots/` | Find common free intervals for `{ faculty_ids, date, min_duration }` |
| `GET` | `/api/v1/timetables/sections/` | List all academic sections |
| `GET` | `/api/v1/timetables/sections/<uuid:section_id>/` | Get weekly timetable for a section (reflecting swaps/exceptions on `?date=`) |
| `GET` | `/api/v1/timetables/faculty/<uuid:faculty_id>/` | Get weekly timetable for a faculty member (reflecting swaps/exceptions on `?date=`) |
| `GET` | `/api/v1/timetables/resources/<uuid:resource_id>/` | Get weekly timetable for a classroom or lab |
| `GET` | `/api/v1/timetables/entries/search/` | Search timetable entries by `?date=`, `?section_id=`, `?department=`, `?q=` |
| `GET` / `POST` | `/api/v1/timetables/exceptions/` | List or create schedule exceptions (`CANCEL`, `SUBSTITUTE`, `RESCHEDULE`, `RESOURCE_CHANGE`) |
| `DELETE` | `/api/v1/timetables/exceptions/<uuid:exception_id>/` | Revoke a schedule exception |
| `GET` | `/api/v1/timetables/substitutions/eligible-faculty/` | Rank eligible substitute faculty (`?entry_id=&date=`) |
| `GET` / `POST` | `/api/v1/timetables/swaps/` | List or approve class swaps |
| `POST` | `/api/v1/timetables/swaps/validate/` | Validate a Same-Class or Cross-Class swap without saving |
| `PATCH` | `/api/v1/timetables/swaps/<uuid:swap_id>/status/` | Update swap status (`PENDING`, `APPROVED`, `REJECTED`, `COMPLETED`) |
| `DELETE` | `/api/v1/timetables/swaps/<uuid:swap_id>/` | Revoke an approved class swap |
| `GET` | `/api/v1/timetables/clashes/summary/` | Summary counts of unresolved and resolved clashes |
| `GET` | `/api/v1/timetables/clashes/` | List detected clashes (`?clash_type=`, `?status=`) |
| `POST` | `/api/v1/timetables/clashes/scan/` | Run full half-open interval clash audit across active entries |
| `POST` | `/api/v1/timetables/clashes/<uuid:clash_id>/resolve/` | Mark a clash as `RESOLVED` with resolution notes |
| `GET` | `/api/v1/audit/logs/` | Fetch governance and change audit logs |
| `POST` | `/api/v1/assistant/query/` | Query the Groq-powered RAG Campus AI assistant |

### Verified Example Responses

**`GET /api/v1/health/`**
```json
{
  "status": "ok",
  "database": "connected",
  "groq_configured": true,
  "groq_model": "qwen/qwen3.8-27b",
  "counts": {
    "sections": 44,
    "faculty": 213,
    "resources": 46,
    "timetable_entries": 908
  }
}
```

**`POST /api/v1/assistant/query/`**
```json
// Request
{
  "query": "Who is free among AIML faculty at 11 AM on Monday?"
}
```
```json
// Response excerpt
{
  "conversation_id": "default",
  "reply": "Based on the verified timetable context for **Monday, December 7, 2026**, during the **11:00 AM - 12:00 PM** slot, the following **AIML** faculty members are confirmed to be **AVAILABLE**...",
  "tools_invoked": [
    {
      "tool_name": "groq_timetable_rag_retrieval",
      "model": "qwen/qwen3.8-27b",
      "documents_retrieved": 1
    }
  ],
  "rag_metadata": {
    "rag_mode": "ACTIVE (Groq qwen/qwen3.8-27b)",
    "retrieved_documents_count": 1
  }
}
```

---

## 10. Database Information

- **Database Engine:** SQLite 3 (`backend/db.sqlite3`), with optional MySQL `8.4` configuration supported in `backend/config/settings.py` via `DB_ENGINE=mysql`.
- **Core Django Models:**
  - `academics`: `Department`, `AcademicTerm`, `AcademicSection`, `Subject`
  - `faculty`: `Faculty` (`id`, `department`, `faculty_code`, `full_name`, `designation`, `email`, `is_active`, `is_outsourced`, `faculty_type`)
  - `resources`: `Resource`, `ResourceBlock`
  - `timetables`: `TimetableVersion`, `TimetableEntry`, `ScheduleException`, `ClassSwap`, `TimetableClash`, `ImportBatch`
  - `audit`: `AuditLog`

### Dataset Snapshot Verified During Deployment
The counts below reflect the pre-seeded SQLite snapshot verified on the live deployment (and are not guaranteed permanent counts if records are modified):

| Entity | Verified Snapshot Count |
| --- | --- |
| **Faculty (`faculty_faculty`)** | `213` active (`AIML: 179`, `BS(DS): 15`, `DS: 7`, `MSC(DS): 7`, `CS: 2`, `M.TECH: 2`, `CSBS: 1`, `IOT: 0`) |
| **Departments (`academics_department`)** | `8` |
| **Subjects (`academics_subject`)** | `564` |
| **Academic Sections (`academics_academicsection`)** | `44` |
| **Resources (`resources_resource`)** | `46` (`23` Classrooms, `23` Laboratories) |
| **Timetable Entries (`timetables_timetableentry`)** | `908` |

> **SQLite Persistence on Render Free Tier:** Because `db.sqlite3` is committed in the repository and `migrate --noinput` is non-destructive, the baseline dataset loads intact on every deploy. However, Render Free Web Services use ephemeral local storage—new runtime changes (such as newly saved swaps or exceptions) persist only while the container remains active and reset to the committed `db.sqlite3` snapshot upon redeploy or spin-down.

---

## 11. Timetable Validation and Testing

### How Swap & Clash Validation Works
1. **Faculty Selection & Filtering:** `GET /api/v1/faculty/all/` annotates each instructor with `scheduled_classes_count`. In Cross-Class Swap, **Teacher 1** and **Teacher 2** default to **"Only teachers with classes (92)"** with independent search inputs, and allow unchecking the filter to inspect all `213` faculty.
2. **Scheduled Class Display:** Selecting a teacher fetches `/api/v1/timetables/faculty/<id>/?date=<swapDate>`, filters out relieved or synthetic takeover IDs (`swap-...`, `sub-...`), and formats sessions as `[Day] HH:MM–HH:MM | Section | Subject (Rm ...)`.
3. **Zero-Class Handling:** When unchecking the scheduled-faculty filter and selecting any of the `121` faculty who have `0` assigned `TimetableEntry` rows, the session dropdown disables (`-- Choose Class Session (0) --`) and displays `"This faculty member has 0 scheduled classes in the active timetable."`
4. **Same-Class & Cross-Class Swap Validation:** `POST /api/v1/timetables/swaps/validate/` calls `ClashDetectionService.validate_swap(...)`, checking both instructors' schedules on `swap_date.weekday()` using half-open interval overlap (`start1 < end2 AND start2 < end1`) so adjacent periods do not conflict.
5. **Overlap Detection:** `ClashDetectionService.scan_and_record_all_clashes()` compares active entries per weekday and records `FACULTY_CLASH`, `CLASSROOM_CLASH`, `LAB_CLASH`, and `SECTION_CLASH` rows (ignoring intentional joint lectures sharing subject, faculty, and identical time bounds).

### Verified Deployment Test Results
The following checks were verified against the live Render deployment (`commit d5b7017`; swaps were tested using **Validate Swap** without saving changes to the database):

- Both Render services (`smart-campus-timetable-api` and `smart-campus-timetable-ui`) are **Live**.
- Backend returned all **`213`** faculty records (`92` with scheduled classes, `121` with `0` scheduled classes).
- **Same-Class Period Swap** validation passed on `2026-12-07` (`II AIML-E`, swapping `08:15–09:05` and `09:05–09:55`) with `"Swap Validation Passed: No timetable overlaps detected!"`
- **Cross-Class Faculty Swap** validation passed on `2026-12-07` between `Dr. S.Srikantha Reddy` (`[Mon] 08:15–09:05 | II AIML-A | Data Structures (Rm 619)`) and `Dr Gurusamy Murugesan` (`[Mon] 09:05–09:55 | III AIML-C | Deep Learning (Rm AFTF-7E)`).
- **Regression Checks Passed:** Complete Faculty Directory (`213` grouped by department), Faculty Availability (`213`), and all three Timetable Matrix views (**Cohort / Section**, **Faculty-Wise**, **Room / Lab-Wise**) loaded and functioned properly.
- **0 console errors** and **0 failed network requests** occurred during the final browser verification pass.

---

## 12. Screenshots

All screenshots below were captured directly from the live deployed application (`https://smart-campus-timetable-ui.onrender.com`):

### Live Campus Availability Dashboard
![Live Campus Availability Dashboard](screenshots/dashboard.png)

### Complete Faculty Directory (Grouped by Department)
![Faculty Directory Grouped by Department](screenshots/faculty-directory.png)

### Academic Timetable Matrix (Room / Lab-Wise View)
![Timetable Matrix View](screenshots/timetable-matrix.png)

### Cross-Class Faculty Swap & Overlap Validation
![Cross-Class Faculty Swap Validation](screenshots/class-swap.png)

---

## 13. Future Enhancements

*(Proposed features—not yet implemented)*

- **Authentication & Role-Based Access Control:** Implement login/token endpoints using `djangorestframework-simplejwt` to restrict Admin Portal mutations (`swaps`, `exceptions`, `clash resolution`) to authorized administrators.
- **Persistent Managed Database:** Migrate production from SQLite to managed PostgreSQL or MySQL (`DB_ENGINE=mysql`) so runtime swaps, exceptions, and audit logs persist permanently across Render deploys and restarts.
- **Automated Timetable Optimization:** Add constraint-based schedule generation for new semesters and automated clash auto-resolution suggestions.
- **Excel / CSV Live Import UI:** Expose `ImportBatch` ingestion directly in the Admin Portal to upload updated semester workbooks without CLI scripts.
- **Multi-Faculty Co-Instructor Timetable Linking:** Link co-instructors stored in `original_text` (`all_faculty`) via a many-to-many relationship so every lab co-instructor's personal schedule and swap eligibility reflect lab sessions directly.

---

## 14. Limitations

- **Render Free Tier Cold Starts:** The backend service sleeps after inactivity; the first request after idle takes ~30–60 seconds, and rapid bursts on free-tier workers can occasionally experience transient `502` responses while waking/restarting.
- **Ephemeral SQLite Storage on Render Free Plan:** Pre-seeded `db.sqlite3` data is always restored from Git, but new runtime mutations do not persist permanently across Render restarts/redeploys without a persistent disk or external database.
- **No Active User Login / RBAC Enforcement:** While `JWTAuthentication` is listed in `REST_FRAMEWORK`, no authentication endpoints or permission classes protect the admin endpoints yet.
- **Faculty Coverage & Naming Variants in Imported Workbook:** Out of `213` faculty rows in `db.sqlite3`, `92` have direct `TimetableEntry.faculty` links while `121` have `0` assigned entries (plus `163` missing `faculty_code` and several spelling variants retained from the source workbook).
- **RAG Keyword Trigger Sensitivity:** `TimetableRAGService.retrieve_context()` relies on phrase patterns (e.g., `"who is free"`, `"free faculty"`); alternate phrasings that do not match a retrieval pattern pass `0` retrieved documents to Groq, causing Groq to decline answering rather than hallucinating.

---

## 15. Contributors

- **Amulothu Harshitha** — Project author & repository owner ([GitHub](https://github.com/AmulothuHarshitha/Time-table-intelligent-time-table-agent)).

---

## 16. License

No `LICENSE` file has been specified in this repository. All rights remain with the repository author unless a license is added.
