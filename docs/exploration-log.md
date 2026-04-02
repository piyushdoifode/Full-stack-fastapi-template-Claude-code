# Exploration Log — FastAPI Full-Stack Template

**Session date:** 2026-04-01  
**Working directory:** `C:\ai\Claude\full-stack-fastapi-template`  
**Model:** Claude Sonnet 4.6  
> **Note:** Exact per-turn wall-clock timestamps are not available to the model.
> Turns are numbered in sequence; all occurred on 2026-04-01.

---

## Session Summary

| Turn | Prompt (condensed) | Key Findings | Artifacts Created |
|------|-------------------|--------------|-------------------|
| 1 | `/init` — Analyze codebase and create CLAUDE.md | Monorepo with FastAPI backend + React frontend; `uv` for Python deps; `bun` for frontend; Docker Compose orchestration; Alembic migrations; Biome linting; Playwright E2E tests; `generate-client.sh` bridges backend OpenAPI → frontend TypeScript SDK | `CLAUDE.md` |
| 2 | Analyze codebase: architecture pattern, directory structure, tech stack, entry points | **Pattern:** Monorepo, not microservices. **Entry points:** `backend/app/main.py`, `frontend/src/main.tsx`, `frontend/src/routes/_layout.tsx` (auth guard), `frontend/src/hooks/useAuth.ts`. **Data flow:** TanStack Query → Generated SDK → axios → Traefik → FastAPI → deps.py (JWT) → crud.py → PostgreSQL | — (analysis only) |
| 3 | Generate Mermaid diagrams: architecture, sequence, ER/state | **Architecture:** Browser → Traefik → FastAPI/nginx → PostgreSQL/Mailcatcher. **Sequence:** 17-step request lifecycle from navigation to rendered data. **ER:** `USER \|\|--o{ ITEM` with cascade delete; all IDs are UUIDs; `created_at` is timezone-aware UTC. **SQLModel pattern:** Base → Create/Update/table=True/Public variants per entity | — (diagrams in chat) |
| 4 | Create Mermaid diagrams (3 focused): architecture, sequence, ER | Confirmed same findings as Turn 3 with cleaner, focused output | — (diagrams in chat) |
| 5 | Create interactive HTML visualization | **7 tabs built:** Architecture, Sequence, ER + class diagrams, Auth flow (login + authorization sequences), Tech stack chips, Annotated file tree, Full API route table with auth levels. **Auto-generated files identified:** `src/client/`, `routeTree.gen.ts` | `architecture-viz.html` |
| 6 | Generate timestamped exploration log | Session documented; exact timestamps unavailable (model limitation) | `exploration-log.md` |

---

## Major Findings Detail

### Architecture
- **Pattern:** Monorepo — single repo, two services (`backend/`, `frontend/`) coordinated by Docker Compose
- **Reverse proxy:** Traefik routes `/api/v1/*` → FastAPI, `/*` → nginx-served SPA
- **Dev workflow:** `docker compose watch` for live reload; frontend runs outside Docker at `localhost:5173`

### Backend
- All SQLModel models **and** Pydantic schemas co-located in one file: `backend/app/models.py`
- All DB operations in one file: `backend/app/crud.py`
- Dependency injection via `backend/app/api/deps.py` — `SessionDep`, `CurrentUser`, `get_current_active_superuser`
- Settings loaded from root `.env` (one level above `backend/`) via pydantic-settings
- `private` router only registered when `ENVIRONMENT=local` — used for test data seeding
- JWT: HS256, 8-day expiry, `sub` = `user.id` (UUID)
- Password hashing: `pwdlib` with argon2/bcrypt

### Frontend
- TanStack Router uses **file-based routing** — `routeTree.gen.ts` is auto-generated, never edited manually
- `src/client/` is fully auto-generated from backend's OpenAPI schema via `scripts/generate-client.sh`
- Auth guard lives in `routes/_layout.tsx` — all protected pages are children of this layout
- `useAuth` hook is the single source of truth for token + current user state

### Database
- Two tables: `user`, `item`
- All primary keys are UUIDs (`uuid.uuid4`)
- `item.owner_id` → `user.id` with `ondelete="CASCADE"` (both FK constraint and SQLModel `cascade_delete=True`)
- `created_at` stored as timezone-aware datetime (UTC)

### API Surface
- **24 endpoints** across 5 routers: `login`, `users`, `items`, `utils`, `private`
- Auth levels: Public / JWT-required / Superuser-only
- `GET /utils/health-check/` — liveness probe (no auth)

### Key Files (non-obvious)
| File | Why it matters |
|------|---------------|
| `backend/app/core/config.py` | `Settings` singleton — reads `../.env`; enforces non-default secrets in non-local envs |
| `scripts/generate-client.sh` | Exports OpenAPI JSON from live backend → runs `openapi-ts` → updates `src/client/` |
| `backend/scripts/prestart.sh` | Runs `alembic upgrade head` + `init_db()` before server starts in Docker |
| `compose.override.yml` | Mounts backend code as volume + enables `--reload`; only affects local dev |
| `frontend/src/client/core/request.ts` | axios instance that auto-attaches `Authorization: Bearer` from localStorage |

---

## Artifacts Produced

| File | Description |
|------|-------------|
| `CLAUDE.md` | Codebase guidance for future Claude Code sessions (commands, architecture, conventions) |
| `architecture-viz.html` | Self-contained interactive HTML explorer with 7 tabs, Mermaid diagrams, zoom controls |
| `exploration-log.md` | This file |
