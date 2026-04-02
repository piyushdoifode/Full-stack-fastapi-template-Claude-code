# Architecture Diagram

System architecture of the Full Stack FastAPI Template — infrastructure, services, and data flow.

## 1. System Infrastructure

```mermaid
graph TB
    subgraph Browser["🌐 Browser"]
        FE["React SPA\nVite + TanStack Router/Query\nlocalhost:5173 (dev)"]
    end

    subgraph DockerCompose["🐋 Docker Compose"]
        TK["⚡ Traefik\nReverse Proxy\n:80 / :443"]

        subgraph FrontendSvc["frontend container"]
            NGINX["nginx\nserves built SPA"]
        end

        subgraph BackendSvc["backend container"]
            PRE["prestart.sh\nalembic upgrade head\ninit_db()"]
            FASTAPI["🐍 FastAPI\nuvicorn :8000"]
            PRE -->|"runs before"| FASTAPI
        end

        subgraph DataSvc["data containers"]
            PG[("🐘 PostgreSQL\n:5432")]
            MC["📬 Mailcatcher\n:1080 UI\n:1025 SMTP"]
        end
    end

    FE -->|"HTTPS"| TK
    TK -->|"/api/v1/*"| FASTAPI
    TK -->|"/*"| NGINX
    FASTAPI -->|"psycopg3 / SQLModel"| PG
    FASTAPI -->|"SMTP :1025"| MC
```

---

## 2. Backend Layer Architecture

```mermaid
graph TD
    A["app/main.py\nFastAPI instance\nCORS + Sentry middleware"]
    B["app/api/main.py\nRouter registration"]
    C["app/api/routes/\nlogin · users · items · utils · private"]
    D["app/api/deps.py\nSessionDep · CurrentUser\nget_current_active_superuser"]
    E["app/crud.py\nAll DB operations"]
    F["app/models.py\nAll SQLModel schemas\n+ Pydantic models"]
    G["app/core/config.py\nSettings singleton\nreads ../.env"]
    H["app/core/security.py\nJWT · password hash"]
    I["app/core/db.py\nSQLAlchemy engine\ninit_db()"]
    PG[("PostgreSQL")]

    A --> B --> C
    C --> D
    C --> E
    D --> F
    D --> H
    E --> F
    E --> PG
    I --> PG
    G -.->|"settings"| A
    G -.->|"settings"| H
    G -.->|"settings"| I
```

---

## 3. Frontend Layer Architecture

```mermaid
graph TD
    A["main.tsx\nRouterProvider\nQueryClientProvider\nThemeProvider"]
    B["routes/__root.tsx\nToaster · Devtools"]
    C["routes/_layout.tsx\nAuth guard\nisLoggedIn() check\nAppSidebar wrapper"]
    D["routes/_layout/index.tsx\nDashboard"]
    E["routes/_layout/items.tsx\nItems CRUD"]
    F["routes/_layout/admin.tsx\nUser management\nsuperuser only"]
    G["routes/_layout/settings.tsx\nProfile · Password\nDelete account"]
    H["Public Routes\nlogin · signup\nrecover-password\nreset-password"]
    I["src/hooks/useAuth.ts\nToken · CurrentUser\nlogin · logout"]
    J["src/client/\nAuto-generated SDK\nNEVER edit manually"]
    K["FastAPI Backend"]

    A --> B
    B --> C
    B --> H
    C --> D & E & F & G
    D & E & F & G --> I
    I --> J --> K
```

---

## 4. Client Generation Pipeline

```mermaid
flowchart LR
    A["Backend\nFastAPI routes\n+ models.py"] -->|"exports"| B["GET /openapi.json"]
    B -->|"scripts/generate-client.sh"| C["frontend/openapi.json"]
    C -->|"openapi-ts"| D["src/client/sdk.gen.ts\nsrc/client/types.gen.ts\nsrc/client/schemas.gen.ts"]
    D -->|"imported by"| E["React Components\nvia TanStack Query"]

    style D fill:#1a1d27,stroke:#f59e0b,color:#f59e0b
```

> ⚠️ `src/client/` is auto-generated. Run `bash ./scripts/generate-client.sh` after every backend API change.
