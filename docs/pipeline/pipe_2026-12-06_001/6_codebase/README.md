# TaskRefuge MVP (local scaffold)

Local/demo codebase for `pipe_2026-10-30_001` — multi-list task manager for Google Tasks refugees.

**Scope of this scaffold:** directory layout, stub FastAPI app, docker-compose for local Postgres/Redis, waitlist static page, and placeholder iOS notes. Not a production App Store binary. No remote GitHub push in this pipeline run.

## Run API locally

```bash
cd apps/api
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 3000
curl http://127.0.0.1:3000/health
```

## Docker (optional local)

```bash
docker compose -f docker/docker-compose.yml up -d
```
