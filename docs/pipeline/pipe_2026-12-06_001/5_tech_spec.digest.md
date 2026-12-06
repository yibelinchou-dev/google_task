# Stage 5 — Tech Spec Digest

**Pipeline**: `pipe_2026-12-06_001`  
**Product**: Multi-list task manager for Google Tasks refugees  
**Created**: 2026-12-06T01:43:07.228830Z  
**Effort**: 280 hours

## Architecture
{'diagram_description': 'iOS client (SwiftUI) talks to a thin FastAPI backend for auth, sync, and Google import jobs. PostgreSQL stores users/lists/tasks; Redis queues import workers; optional local-only mode keeps tasks on-device until Pro sync is enabled. Waitlist is a static Next.js page posting to the same API.', 'key_components': [{'name': 'iOS SwiftUI client', 'responsibility': 'Multi-list sidebar, archive/search UI, StoreKit paywall, offline-first task editing'}, {'name': 'FastAPI sync & import API', 'responsibility': 'Auth, CRUD sync, Google OAuth import jobs, calendar sync webhooks'}, {'name': 'PostgreSQL + Redis', 'responsibility': 'Durable task data and async import/worker queue with retries'}, {'name': 'Waitlist web (Next.js)', 'responsibility': 'Capture switch-intent emails and list-count for interviews before App Store launch'}], 'data_flow': 'User edits tasks on device → local SQLite mirror → sync API upserts to Postgres when online. Import flow: OAuth → enqueue Redis job → worker pulls Google Tasks pages → writes lists/tasks → client polls job status. Calendar sync maps recurring tasks to Google Calendar events via separate OAuth scope.'}

## Stack
{
  "frontend": {
    "framework": "SwiftUI (iOS) + Next.js 15 (waitlist)",
    "languages": [
      "Swift",
      "TypeScript"
    ],
    "key_libraries": [
      "StoreKit 2",
      "SwiftData/SQLite",
      "TanStack Query",
      "Tailwind"
    ]
  },
  "backend": {
    "framework": "FastAPI",
    "language": "Python 3.12",
    "runtime": "uvicorn",
    "key_libraries": [
      "SQLAlchemy",
      "Pydantic v2",
      "httpx",
      "celery/rq",
      "Sentry SDK"
    ]
  },
  "database": {
    "primary": "PostgreSQL 16",
    "cache": "Redis 7",
    "search": "PostgreSQL full-text search"
  },
  "infrastructure": {
    "hosting": "Local Docker Compose for demo; Railway/Neon optional later (not used this run)",
    "container_orchestration": "Docker Compose (local/staging demo)",
    "monitoring": [
      "Sentry (stub)",
      "structured logs"
    ],
    "ci_cd": "GitHub Actions (local workflow files only; no remote push in this run)"
  }
}

## API contracts (5)
- GET /v1/lists
- GET /v1/lists/{list_id}/tasks
- POST /v1/import/google-tasks
- GET /v1/import/jobs/{job_id}
- POST /v1/waitlist

## Phases
- {'phase': 'Phase 1 — Core lists + offline iOS shell', 'duration_weeks': 3, 'deliverables': ['SwiftUI multi-list sidebar', 'Local SQLite CRUD', 'Basic FastAPI auth + lists API'], 'dependencies': [], 'success_criteria': ['Demo with 40 seeded lists switches smoothly', 'Unit tests for list/task models pass']}
- {'phase': 'Phase 2 — Import, archive/search, Pro gate', 'duration_weeks': 3, 'deliverables': ['Google import worker', 'Archive + FTS', 'StoreKit paywall stub'], 'dependencies': ['Phase 1 — Core lists + offline iOS shell'], 'success_criteria': ['Fixture import completes with <1% loss', 'Search finds archived tasks']}
- {'phase': 'Phase 3 — Validate launch kit', 'duration_weeks': 2, 'deliverables': ['Waitlist page', 'Calendar sync MVP', 'Local staging demo + metrics stubs'], 'dependencies': ['Phase 2 — Import, archive/search, Pro gate'], 'success_criteria': ['Waitlist captures emails', 'Stage 8/9 local artifacts generated']}
