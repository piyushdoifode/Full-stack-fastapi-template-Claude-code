# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack Overview

Full-stack web app template:
- **Backend**: FastAPI + SQLModel + PostgreSQL + Alembic, managed with `uv`
- **Frontend**: React 19 + TypeScript + Vite + TanStack Router/Query + Tailwind CSS + shadcn/ui
- **Infrastructure**: Docker Compose (dev + prod), Traefik reverse proxy
- **Auth**: JWT via `pyjwt` + `pwdlib` (argon2/bcrypt)

## Development

The primary dev workflow uses Docker Compose with live reload:

```bash
docker compose watch          # Start all services with file sync/reload
docker compose exec backend bash   # Shell into backend container
```

Local URLs (development):
- Frontend: http://localhost:5173
- Backend API: http://localhost/api/v1
- API docs: http://localhost/docs
- Mailcatcher: http://localhost:1080

## Backend

Dependencies managed with `uv` from `./backend/`:

```bash
uv sync                            # Install dependencies
source .venv/bin/activate          # Activate venv

# Linting (run from backend/)
mypy app
ruff check app
ruff format app --check

# Run tests (inside Docker container)
docker compose exec backend bash scripts/tests-start.sh
docker compose exec backend bash scripts/tests-start.sh -x   # stop on first failure

# Run a single test file
docker compose exec backend bash -c "pytest tests/api/routes/test_items.py"
```

Test coverage report is generated at `htmlcov/index.html`.

### Backend Architecture

- `backend/app/models.py` — all SQLModel models (DB tables + Pydantic schemas in one place). Each entity has: `Base` (shared fields), `Create`/`Update` (API input), table model (`table=True`), and `Public` (API output) variants.
- `backend/app/crud.py` — all database CRUD operations
- `backend/app/api/routes/` — FastAPI route handlers
- `backend/app/api/deps.py` — shared FastAPI dependencies: `SessionDep`, `CurrentUser`, `get_current_active_superuser`
- `backend/app/core/config.py` — settings loaded from root `.env` via pydantic-settings
- `backend/app/core/security.py` — password hashing, JWT creation
- `backend/app/alembic/versions/` — migration files

The `private` router (only loaded in `ENVIRONMENT=local`) provides test utilities.

### Database Migrations

Run inside the backend container:

```bash
alembic revision --autogenerate -m "Description of change"
alembic upgrade head
```

Always commit the generated migration file. Alembic auto-imports models from `app/models.py`.

## Frontend

Uses `bun` (preferred) or Node.js from `./frontend/`:

```bash
bun install
bun run dev          # Dev server at http://localhost:5173
bun run build        # Production build
bun run lint         # Biome lint + format (auto-fix)
```

### Frontend Architecture

- Routing: TanStack Router with file-based routes in `src/routes/`. `routeTree.gen.ts` is auto-generated — do not edit manually.
- API client: `src/client/` is auto-generated from the OpenAPI schema — do not edit manually.
- State/data fetching: TanStack Query throughout.
- UI components: shadcn/ui components in `src/components/ui/`, feature components in `src/components/{Admin,Items,UserSettings,Common,Sidebar}/`.

### Regenerating the Frontend Client

Run after any backend API changes:

```bash
bash ./scripts/generate-client.sh
```

This exports the OpenAPI JSON from the backend, places it in `frontend/openapi.json`, and runs `openapi-ts` to regenerate `src/client/`.

### End-to-End Tests

```bash
docker compose up -d --wait backend
bunx playwright test           # Run all E2E tests
bunx playwright test --ui      # Interactive UI mode
```

## Configuration

All config lives in the root `.env` file. Key variables:
- `SECRET_KEY`, `FIRST_SUPERUSER_PASSWORD`, `POSTGRES_PASSWORD` — must be changed from `changethis` before any non-local deployment (enforced by pydantic validators)
- `ENVIRONMENT` — `local` | `staging` | `production` (affects CORS, private routes, secret validation strictness)
- `POSTGRES_SERVER`, `POSTGRES_USER`, `POSTGRES_DB` — database connection
- `VITE_API_URL` — set in `frontend/.env` to use a remote backend

The backend reads `../.env` (one level above `backend/`) via pydantic-settings.

## Email Templates

Email templates use MJML. Source files are in `backend/app/email-templates/src/*.mjml`, compiled output goes to `backend/app/email-templates/build/*.html`. Use the VS Code MJML extension (`MJML: Export to HTML`) to compile.
