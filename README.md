# TechBharat AI CoE – Cohort #2
## Project C2-22: Generative AI-Powered Utility Virtual Assistant (**UtilityAI**)
**Authors:** Gollavilli Shanmukh Vardhan Sai, Panam Victor Komal  
**Mentor Assessment Target:** Production-Ready MVP Sign-Off  
**Stack:** React 18, TypeScript, Vite, Tailwind CSS, Lucide Icons, FastAPI (Python 3.13 / 3.11), MongoDB Atlas / MongoMock, PyMuPDF (`fitz`) + BM25 RAG, OpenRouter LLM API (`openrouter/free`), Firebase Auth & RBAC.

---

## Executive Overview
**UtilityAI** is a role-aware Generative AI platform designed for municipal and state utility organizations spanning **Electricity, Water, Gas, Telecom, and Solid Waste Management**.

The system resolves citizen query fragmentation and operational bottlenecks by unifying:
1. **Hybrid Grounded RAG + ChatGPT-Style Generative AI**: Semantic BM25 retrieval over verified utility circulars and SOPs (`DOC001`–`DOC004` public, `SOP_INTERNAL_001`–`002` internal) with page citations, combined with OpenRouter LLM generation (`openrouter/free` with free-tier fallbacks) for general/technical queries and mid-flow clarifying questions.
2. **Real-Time Technician Location & Citizen GPS Tracking**: Field technicians update live GPS location strings, coordinates (`lat`, `lng`), and dispatch milestones (`En Route`, `Arrived at Site`, `Completed`) via `PATCH /api/requests/{id}/dispatch`; Haversine distance/ETA and 4-step resolution milestones sync live to the Citizen Dashboard banner, Requests view, and GPS Radar modal.
3. **Strict 4-Role Access Control (RBAC)**: Multi-tenant enforcement where **Customers** see only their own records and public SOPs, **Technicians** manage field dispatches and safety SOPs, **Employees** oversee operational telemetry, and **Administrators** govern users, audit logs, knowledge ingestion, and system settings.
4. **Single Source of Truth Telemetry**: Shared `StatsService` powering 500+ service requests (`SR000001`–`SR000500+`), 250+ complaints (`CMP000001`–`CMP000250+`), 100 SCADA operational logs (`INC00001`–`INC00100`) across Municipal Wards 1–40, and 105+ registered users.
5. **Safe PDF Ingestion Pipeline**: Admin PDF uploads via `POST /api/knowledge/upload` extract clean UTF-8 text server-side with PyMuPDF and guard `/api/knowledge/ingest` against raw binary PDF streams.

---

## Live Deployments
- **Frontend (Vercel):** Deployed via `frontend/` (Vite React SPA)
- **Backend (Render):** Deployed via `render.yaml` (`backend/` FastAPI + MongoDB Atlas + OpenRouter)
- **Presentation Script:** [docs/UtilityAI_C2_22_6_Minute_Presentation_Script.pdf](docs/UtilityAI_C2_22_6_Minute_Presentation_Script.pdf)

---

## Running Locally

### Option 1: Enterprise Full-Stack (FastAPI + React Vite SPA)
Start the FastAPI backend on port **8000**:
```powershell
cd c:\C2-22\backend
& "C:\Users\SHANMUKH\AppData\Local\Programs\Python\Python313\python.exe" -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```
Start the React Vite dev server (hot-reload with `/api` proxy to port `8000`):
```powershell
cd c:\C2-22\frontend
npm run dev
```
- **Frontend:** `http://localhost:5173`
- **Backend Swagger Docs:** `http://127.0.0.1:8000/docs`

### Option 2: Standalone Express + SQLite Server
```powershell
cd c:\C2-22
node server.js
# Open http://localhost:3000
```

---

## Environment Configuration
See [`.env.example`](.env.example) and [`backend/.env.example`](backend/.env.example). Core `backend/.env` settings:
```env
OPENROUTER_API_KEY=your-openrouter-api-key
OPENAI_API_KEY=your-openrouter-api-key
OPENAI_BASE_URL=https://openrouter.ai/api/v1
OPENAI_MODEL=openrouter/free
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=utility_virtual_assistant
USE_MOCK_MONGO=true
DEMO_MODE=false
FIREBASE_PROJECT_ID=techbharat-c222-utility
CHROMA_PERSIST_DIRECTORY=./chroma_db
PORT=8000
```

---

## Role-Based Access Control (RBAC) & Active Personas
Switch personas at any time from the top navigation bar or login view:

| Persona | User ID | Role | Location / Department | Permissions & Capabilities |
| :--- | :--- | :--- | :--- | :--- |
| **John Doe** | `CUST0001` | Customer | Riverside / Customer | View own service requests & complaints, live Technician GPS map, guided intake flows, public SOPs & AI chat. |
| **Priya Singh** | `EMP0001` | Employee | Green Park / Operations | View all service requests & complaints, Municipal Ward 1–40 outage heatmap, AI operational summary, ticket assignment & internal SOPs. |
| **Rajesh Kumar** | `TECH0001` | Technician | Tech Zone / Field Engineering | View assigned field dispatch queue, update live GPS location/coordinates, mark `En Route` / `Arrived at Site` / `Completed`, access internal safety SOPs. |
| **Amit Kumar** | `ADM0001` | Administrator | Central Office / Administrator | Full governance: user provisioning, PDF SOP ingestion (`/api/knowledge/upload`), audit logs, and **System & Infra** diagnostics. |

### Security Isolation
If `CUST0001` attempts to inspect `SR000001` (owned by `CUST0010`) or access `/api/admin/*`, the backend enforces ownership/role verification server-side and returns **HTTP 403 Forbidden**.

---

## Frontend Page Breakdown
1. **Public Portal (`/`)**: Utility service showcase, SOP access, and role entry.
2. **AI Chat Assistant (`/chat`)**: Conversational RAG + OpenRouter AI with verified citations, ticket cards, and guided multi-step workflows (with mid-flow Q&A resume).
3. **Customer Dashboard (`/customer-dash`)**: Personal KPIs, requests/complaints, and **Live Field Technician GPS Dispatch** banner + interactive tracker modal.
4. **Technician Field Dashboard (`/technician-dash`)**: Active dispatch queue with **Update Location** / **Auto GPS**, `En Route`, `Arrived`, and `Complete` sync actions, critical SCADA alerts, and field copilot.
5. **Employee Dashboard (`/employee-dash`)**: Operational summary card, severity donut chart, and live ticket triage.
6. **Admin Dashboard (`/admin-dash`)**: User directory stats, PDF ingestion metrics, and audit monitoring.
7. **Service Requests (`/requests`)**: Searchable/filterable registry with live technician GPS badge and tracker modal launcher.
8. **Complaints Registry (`/complaints`)**: Grievances across billing, outages, pressure, and metering.
9. **Operations & Heatmap (`/operations`)**: Municipal Ward 1–40 telemetry grid, fleet GPS dispatch editor, and LLM executive briefing.
10. **Knowledge Base (`/knowledge`)**: Public/Internal SOP inventory, live PyMuPDF PDF upload, and BM25 semantic search.
11. **Audit Logs (`/audit`)**: Tamper-evident MongoDB audit stream.
12. **Settings (`/settings`)**: User preferences and Administrator **System & Infra** controller with live integration health pings.

---

## Backend REST APIs (FastAPI)

### Authentication & Health
- `GET /api/health` — Service & LLM architecture status
- `GET /api/stats` — Unified `StatsService` KPIs
- `GET /api/auth/me` — Verified caller identity & role

### Conversational AI
- `POST /api/chat` / `POST /api/chat/message` — Hybrid RAG + live DB + OpenRouter query router
- `GET /api/chat/history` — Session conversation history

### Knowledge Base & RAG
- `POST /api/knowledge/upload` — Base64 PDF/TXT upload with server-side PyMuPDF extraction & binary guard (Admin)
- `POST /api/knowledge/ingest` — Text SOP ingestion with binary stream guard (Admin)
- `POST /api/knowledge/search` — Role-filtered BM25 vector search
- `GET /api/knowledge/documents` — Indexed SOP inventory (`public` vs `internal` by role)
- `DELETE /api/knowledge/documents/{document_id}` — Remove document from MongoDB & index (Admin)

### Service Requests, Live GPS Dispatch & Complaints
- `GET /api/requests` / `GET /api/requests/{request_id}` / `POST /api/requests`
- `PATCH /api/requests/{request_id}` — Operational status/assignment update (Staff/Tech/Admin)
- `PATCH /api/requests/{request_id}/dispatch` — Live technician location, coordinates, Haversine ETA/distance, and status sync (Tech/Employee/Admin)
- `GET /api/requests/{request_id}/tracking` — Customer-isolated live GPS telemetry & 4-step milestones
- `GET /api/complaints` / `POST /api/complaints` / `PATCH /api/complaints/{complaint_id}`

### Operations, Admin & Settings
- `GET /api/operations/stats` / `GET /api/operations/logs` / `POST /api/operations/summarize`
- `GET /api/admin/users` / `POST /api/admin/users/employee` / `POST /api/admin/users/administrator` / `GET /api/admin/audit-logs`
- `GET /api/settings/me` / `PUT /api/settings/me`
- `GET /api/settings/system` / `PUT /api/settings/system` / `GET /api/settings/integrations` / `POST /api/settings/integrations/{service_name}/test` (Admin)

---

## Verification Commands
```powershell
# Backend consistency & unit tests
& "C:\Users\SHANMUKH\AppData\Local\Programs\Python\Python313\python.exe" -m unittest backend/tests/test_data_consistency.py
& "C:\Users\SHANMUKH\AppData\Local\Programs\Python\Python313\python.exe" scripts/verify_consistency.py

# Frontend TypeScript check, Vite build & Vitest suite
cd c:\C2-22\frontend
npm run build
npm test
```
