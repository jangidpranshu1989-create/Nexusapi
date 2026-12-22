# NexusAPI

A marketplace for ready-made backend systems. Developers upload small API projects (for example a blog CMS, contact form handler or feedback collector), users browse them by category, read reviews and download them as ready-to-run code. An admin panel handles developer verification and moderation.

The repo also contains **Nexus Agent**, an experimental multi-agent code generator that turns an idea into a PRD, a file plan and the generated code.

## Features

- Email and password auth with JWT, plus email OTP through Gmail SMTP
- Browse systems by category, with detail pages, ratings and reviews
- Download systems as zip files
- Developer verification and a system upload flow
- Profile and settings pages
- Admin dashboard for users, systems and reviews
- Installable frontend (manifest and service worker)

## Tech stack

| Part | Tools |
| --- | --- |
| API | Python, FastAPI, Uvicorn, python-jose, passlib/bcrypt |
| Database | SQLite (`app/db/schema.sql`, seed scripts) |
| Frontend | HTML, CSS and JS pages in `frontend/`, plus a Vite/React entry |
| Agent | Node.js scripts: `nexus_core.js`, `nexus_planner.js`, `nexus_coder.js`, `nexus_executor.js`, `model_router.js` |

## API overview

All routes are under `/api/v1`: `auth`, `systems`, `systems/{id}/reviews`, `categories`, `download`, `developer`, `admin`, `profile`, `settings` and `health`. Interactive docs are at `/docs` once the server is running.

## Getting started

```bash
git clone https://github.com/jangidpranshu1989-create/Nexusapi.git
cd Nexusapi
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env     # set JWT_SECRET, DB_PATH, GMAIL_ADDRESS, GMAIL_APP_PASSWORD
python app/db/seed_categories.py
./run.sh                 # http://localhost:8000
```

`GMAIL_APP_PASSWORD` must be a 16-character Google App Password.

## Project structure

```
app/            FastAPI app: core (security, email), db, routes, schemas
frontend/       Web UI pages and static assets
system_files/   Sample systems that can be downloaded
scripts/        Migrations and sample data
backend/        Node.js prototype server
nexus_*.js      Nexus Agent pipeline
```
