# Silent Dynamic Tracker (SDT)

A frictionless, completely silent, and dynamic journaling web application engineered for rapid, late-night logging on mobile and desktop devices. 

Silent Dynamic Tracker eliminates traditional journaling friction with a rapid-tap checklist interface, automatic environmental data enrichment, zero local database persistence, and direct, secure synchronization to the user's personal Google Drive.

---

## Table of Contents

- [Core Principles](#core-principles)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
  - [Logical Architecture](#logical-architecture)
  - [Google Drive File Storage Schema](#google-drive-file-storage-schema)
- [Tech Stack](#tech-stack)
- [Project Directory Structure](#project-directory-structure)
- [Getting Started & Local Setup](#getting-started--local-setup)
  - [Prerequisites](#prerequisites)
  - [Environment Configuration](#environment-configuration)
  - [Running the Backend (FastAPI)](#running-the-backend-fastapi)
  - [Running the Frontend (Vite + React)](#running-the-frontend-vite--react)
- [Testing & Quality Assurance](#testing--quality-assurance)
  - [Unified Local CI Verification](#unified-local-ci-verification)
  - [Running Tests Separately](#running-tests-separately)
- [Coding Standards & Compliance](#coding-standards--compliance)

---

## Core Principles

- **Zero Local Database Persistence:** No local storage, IndexedDB, or SQLite databases. All application data lives exclusively in the user's personal Google Drive. Transient draft state is strictly kept in memory and discarded upon page refresh or session close.
- **Lightweight Boot Footprint:** On startup, the app loads only two small configuration and index files (`config.json` and `summary_index.json`, typically ~KBs). Full daily payloads are fetched on-demand (lazy-loaded).
- **Privacy by Design:** Scoped strictly to `https://www.googleapis.com/auth/drive.file` — the application can only access and modify files it explicitly created. No background geolocation or tracking; location is entered manually when desired.
- **Frictionless Late-Night Logging:** Designed specifically for 2:00 AM use: low cognitive overhead, large 48px touch targets, silent interactions, and intelligent midnight rollover resolution.

---

## Key Features

### 1. Rapid-Tap Questionnaire & Quick-Add
- Tap-friendly option chips for single-choice and multi-choice standard questions (e.g., mood, energy level, activities, symptoms).
- **Quick-Add Options:** Allows ad-hoc addition of temporary options (e.g., "Insomnia") during a session.
- **Option Pinning:** Ad-hoc options can be permanently promoted to the user's questionnaire config with a single tap.

### 2. Midnight Rollover Detection (00:00 – 04:59)
- Automatically detects if the user is logging in the early morning hours.
- Prompts whether the log corresponds to **Yesterday** (default assumption for late-night reflections) or **Today**, with an optional custom calendar date override.

### 3. Environmental Weather & AQI Enrichment
- Enriches daily logs with ambient temperature, weather conditions, and US EPA Air Quality Index (AQI) via a FastAPI backend proxy to WeatherAPI.com.
- **Date Eligibility Guard:** Live weather querying is restricted to eligible windows (today and yesterday).
- **Manual Editing:** When logging past dates ($> 1$ day ago) or when offline, users can inspect and manually enter/edit environmental metrics in the History view.

### 4. Daytime & Nighttime Shallow Merging
- Automatically detects if a daily payload already exists on Google Drive for the selected date.
- Executes an intelligent shallow merge: updates MCQ responses and notes while preserving daytime records, preventing accidental overwrites.

### 5. Multi-Year History Timeline & Compound Filtering
- Instant timeline filtering over hundreds of records directly from the in-memory summary index without network latency.
- Compound filtering supporting Year, Month, MCQ values, and switchable match logic (**AND** / **OR**).
- **Lazy Hydration:** Clicking a timeline card downloads and displays the full text notes and environmental conditions on-demand.

### 6. Client-Side Bulk Data Portability
- **Summary Spreadsheet (`.csv`):** Exports the full summary index to an RFC-4180 compliant CSV entirely client-side.
- **Full JSON Archive (`.zip`):** Concurrently downloads all daily log files from Google Drive in controlled batches and compiles them into a ZIP archive using JSZip.

### 7. Theming & Accessibility
- Accessible Day/Night mode toggle with system preference detection and accessible ARIA attributes.
- Non-blocking, stacked toast notifications for immediate user feedback.

---

## System Architecture

### Logical Architecture

```mermaid
graph TD
    subgraph CLIENT["Client Browser (React + TypeScript)"]
        UI["UI Layer (Checklist, History, Export, Theme)"]
        SS["Session State (Pure In-Memory)"]
        SL["Service Layer (Auth, Drive, Weather, Merge, Export)"]
        UI <--> SS <--> SL
    end

    subgraph BACKEND["Backend Service (FastAPI + Python 3.13)"]
        PROXY["Weather & AQI Proxy Controller"]
    end

    subgraph GOOGLE["Google Cloud Services"]
        GIS["Google Identity Services (OAuth 2.0)"]
        GDRIVE["Google Drive REST API v3"]
    end

    subgraph EXTERNAL["External Weather Provider"]
        WAPI["WeatherAPI.com"]
    end

    SL -->|OAuth 2.0 Token| GIS
    SL -->|REST API v3 (drive.file)| GDRIVE
    SL -->|HTTP GET /api/weather| PROXY
    PROXY -->|HTTPS| WAPI
```

### Google Drive File Storage Schema

All persistent application data resides in a single dedicated folder on the user's Google Drive:

```
Google Drive/
└── SilentDynamicTracker/             <-- Root app folder (MIME: folder)
    ├── config.json                   <-- Questionnaire schema & custom options
    ├── summary_index.json            <-- In-memory cache index for timeline & filters
    └── logs/                         <-- Daily logs subdirectory
        ├── 2026-11-09.json           <-- Full daily log payload
        ├── 2026-11-10.json
        └── ...
```

---

## Tech Stack

### Frontend
- **Framework:** React 18 (Functional components, hooks, React Context)
- **Language:** TypeScript 5.6 (strict mode enabled, zero `any` types)
- **Build Tool:** Vite 5.4 with CSS Modules
- **Archiving & Compression:** JSZip 3.10
- **Testing:** Vitest 2.1, React Testing Library, JSDOM, V8 Coverage

### Backend
- **Framework:** FastAPI 0.115 (Asynchronous REST API)
- **Language:** Python 3.13
- **ASGI Server:** Uvicorn 0.32
- **Validation:** Pydantic v2.10
- **HTTP Client:** HTTPX 0.28
- **Testing & Quality:** Pytest 8.3, pytest-asyncio, pytest-cov, Ruff 0.8, Mypy 1.13 (strict)

---

## Project Directory Structure

```
silent-dynamic-tracker/
├── backend/
│   ├── app/
│   │   ├── constants/            # Application and weather constants
│   │   ├── controllers/          # FastAPI routers (WeatherController)
│   │   ├── models/               # Pydantic schemas and enums
│   │   ├── services/             # WeatherService (WeatherAPI.com integration)
│   │   └── main.py               # ApplicationServer entrypoint
│   ├── tests/                    # Backend unit and integration tests (100% coverage)
│   └── pyproject.toml            # Backend dependencies, ruff, mypy, pytest config
│
├── frontend/
│   ├── src/
│   │   ├── components/           # UI components (Auth, Checklist, History, Export, Theme)
│   │   ├── constants/            # Named constants (zero magic literals)
│   │   ├── context/              # React Context providers (Auth, DriveSync, Toast)
│   │   ├── errors/               # Custom typed error classes
│   │   ├── hooks/                # Custom React hooks encapsulating business logic
│   │   ├── services/             # Pure TypeScript domain services
│   │   ├── types/                # Strict TypeScript interfaces and type definitions
│   │   ├── utils/                # Pure formatting and date utilities
│   │   ├── App.tsx               # Root component
│   │   └── main.tsx              # Application mount entrypoint
│   ├── src/tests/
│   │   ├── components/           # Component unit tests
│   │   ├── hooks/                # Hook unit tests
│   │   ├── services/             # Service unit tests
│   │   └── integration/          # E2E integration user journey tests
│   ├── package.json
│   ├── tsconfig.json             # Strict TypeScript configuration
│   └── vite.config.ts            # Vite build and proxy configuration
│
├── scripts/
│   └── verify_all.sh             # Master local CI verification script
└── documentation/                # High-level designs, requirements, and coding standards
```

---

## Getting Started & Local Setup

### Prerequisites

- **Python 3.13+** (using project environment: `source ~/python_envs/p313_llm/bin/activate`)
- **Node.js v22 LTS** and **npm**

### Environment Configuration

1. **Backend Configuration (`backend/.env`):**
   ```bash
   WEATHER_API_KEY="your_weatherapi_key_here"
   ```
   *(Optional: If not supplied, weather requests gracefully return null and allow manual entry).*

2. **Frontend Configuration (`frontend/.env`):**
   ```bash
   VITE_GOOGLE_CLIENT_ID="your_google_client_id.apps.googleusercontent.com"
   ```
   *(Optional: If not supplied, falls back to the default configured client ID. For a detailed walkthrough on setting up Google Cloud OAuth credentials and Drive scopes, see the [Google Drive Integration Guide](documentation/setup/google_drive_integration.md)).*

---

### Running the Backend (FastAPI)

1. Open a terminal tab and navigate to the backend directory:
   ```bash
   cd backend
   source ~/python_envs/p313_llm/bin/activate
   ```
2. Start the Uvicorn ASGI server:
   ```bash
   uv run python -m app.main
   ```
3. The server starts at `http://localhost:8000`:
   - Health check: `http://localhost:8000/api/health`
   - Interactive Swagger Docs: `http://localhost:8000/docs`

---

### Running the Frontend (Vite + React)

1. Open a second terminal tab and navigate to the frontend directory:
   ```bash
   cd frontend
   npm install
   ```
2. Start the Vite development server:
   ```bash
   npm run dev
   ```
3. Access the web application at `http://localhost:5173`.
   *(Vite automatically proxies `/api` calls directly to `http://localhost:8000`)*.

---

## Testing & Quality Assurance

### Unified Local CI Verification

Run the master verification script from the project root to execute the complete local CI pipeline:

```bash
./scripts/verify_all.sh
```

This automated script runs the following 6 stages and requires 100% clean passes:
1. **Backend Linting:** `ruff check .`
2. **Backend Type Checking:** `mypy app --strict`
3. **Backend Unit & Coverage Tests:** `pytest` (asserting $\ge 90\%$ branch/statement coverage)
4. **Frontend Linting:** `eslint .`
5. **Frontend Type Checking:** `tsc --noEmit`
6. **Frontend Unit & Integration Tests:** `vitest --coverage` (asserting $\ge 90\%$ branch/statement coverage)

### Running Tests Separately

- **Backend tests:**
  ```bash
  cd backend
  source ~/python_envs/p313_llm/bin/activate
  uv run pytest
  ```

- **Frontend tests:**
  ```bash
  cd frontend
  npm run test -- --coverage
  ```

- **Frontend integration tests only:**
  ```bash
  cd frontend
  npx vitest run src/tests/integration/
  ```

---

## Coding Standards & Compliance

The project enforces strict coding standards verified via automated checks:

| Rule | Python Backend Requirement | Frontend TypeScript Requirement |
|---|---|---|
| **Architecture** | Strict OOP (all functions inside classes) | Functional React components; zero business logic in components |
| **Logic Limits** | Method body $\le 20$ logical lines | Function/component logic $\le 30$ lines; JSX blocks $\le 50$ lines |
| **File Limits** | File length $\le 500$ lines | File length $\le 300$ lines |
| **Typing** | Strict typing (`mypy --strict`, zero untyped defs) | Strict TypeScript (`tsconfig.json` `"strict": true`, zero `any`) |
| **Literals** | No magic strings/numbers; named constants | File-scoped or shared constants; zero magic literals |
| **Coverage** | $\ge 90\%$ branch & line coverage (**100% achieved**) | $\ge 90\%$ branch & line coverage (**> 99% achieved**) |
| **Persistence**| Stateless backend | Zero local database persistence; Google Drive as single source of truth |

---

## License

This project is open-source and available under the [MIT License](LICENSE).
