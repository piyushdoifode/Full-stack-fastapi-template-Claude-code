1.Architecture Diagram
 graph TB
      subgraph Client["🌐 Browser"]
          FE["React SPA\nVite + TanStack Router/Query"]
      end

      subgraph Docker["🐋 Docker Compose"]
          TK["Traefik\nReverse Proxy :80/:443"]

          subgraph Frontend["frontend container"]
              NGINX["nginx"]
          end

          subgraph Backend["backend container"]
              FASTAPI["FastAPI\nuvicorn"]
          end

          subgraph Data["data containers"]
              PG[("PostgreSQL\n:5432")]
              MC["Mailcatcher\n:1080"]
          end
      end

      FE -->|HTTPS| TK
      TK -->|"/api/v1/*"| FASTAPI
      TK -->|"/*"| NGINX
      FASTAPI -->|psycopg3 / SQLModel| PG
      FASTAPI -->|SMTP| MC
	 




2. Sequence Diagram
sequenceDiagram
      actor User
      participant Router as TanStack Router
      participant Query as TanStack Query
      participant SDK as Generated SDK
      participant Traefik
      participant API as FastAPI
      participant Deps as deps.py
      participant CRUD as crud.py
      participant DB as PostgreSQL

      User->>Router: Navigate to /items
      Router->>Router: _layout.tsx auth guard
      Router->>Query: useQuery(itemsQueryOptions)
      Query->>SDK: ItemsService.readItems()
      SDK->>Traefik: GET /api/v1/items + Bearer token
      Traefik->>API: Forward request
      API->>Deps: get_current_user()
      Deps->>DB: SELECT user WHERE id = jwt.sub
      DB-->>Deps: User row
      Deps-->>API: CurrentUser injected
      API->>CRUD: get_items(owner_id)
      CRUD->>DB: SELECT items WHERE owner_id = ...
      DB-->>CRUD: Item rows
      CRUD-->>API: ItemsPublic
      API-->>SDK: 200 JSON
      SDK-->>Query: Typed response
      Query-->>Router: Cache + re-render
      Router-->>User: Items displayed

 



3. ER Diagram
erDiagram
      USER {
          uuid id PK
          string email UK
          string hashed_password
          string full_name
          bool is_active
          bool is_superuser
          datetime created_at
      }

      ITEM {
          uuid id PK
          string title
          string description
          uuid owner_id FK
          datetime created_at
      }

      USER ||--o{ ITEM : "owns (cascade delete)"
	 











4.State Diagram
stateDiagram-v2
      [*] --> CheckingAuth : App load

      CheckingAuth --> Unauthenticated : No token in localStorage
      CheckingAuth --> ValidatingToken : Token found

      ValidatingToken --> Authenticated : GET /users/me → 200
      ValidatingToken --> Unauthenticated : 401 / 403 (token expired)

      Unauthenticated --> Authenticated : Login success\n(token stored)

      state Authenticated {
          [*] --> Dashboard
          Dashboard --> Items : Navigate /items
          Dashboard --> Admin : Navigate /admin\n(superuser only)
          Dashboard --> Settings : Navigate /settings

          state Settings {
              [*] --> Profile
              Profile --> ChangePassword
              Profile --> DeleteAccount
              DeleteAccount --> ConfirmDelete
          }
      }

      Authenticated --> Unauthenticated : Logout\n(token cleared)
      Authenticated --> Unauthenticated : Token expired\n(401 response)
      ConfirmDelete --> [*] : Account deleted	 























5. Frontend ↔ Backend Communication
graph LR
      subgraph FE["Frontend"]
          COMP["React Component"]
          QHOOK["TanStack Query\nuseQuery / useMutation"]
          SDK["Generated SDK\nsrc/client/sdk.gen.ts"]
          AXIOS["axios instance\nsrc/client/core/request.ts"]
      end

      subgraph NET["Network"]
          TOKEN["Authorization:\nBearer JWT"]
          TRAEFIK["Traefik\n:80"]
      end

      subgraph BE["Backend"]
          ROUTE["FastAPI Route"]
          DEP["deps.py\nJWT validation"]
          CRUD_BE["crud.py"]
          DB_BE[("PostgreSQL")]
      end

      COMP -->|"queryFn / mutationFn"| QHOOK
      QHOOK -->|"Service.method()"| SDK
      SDK -->|"builds request"| AXIOS
      AXIOS -->|"attaches token\nfrom localStorage"| TOKEN
      TOKEN -->|"HTTPS"| TRAEFIK
      TRAEFIK -->|"/api/v1/*"| ROUTE
      ROUTE -->|"Depends()"| DEP
      DEP -->|"validated session"| ROUTE
      ROUTE -->|"session + params"| CRUD_BE
      CRUD_BE <-->|"SQLModel"| DB_BE
      CRUD_BE -->|"*Public model"| ROUTE
      ROUTE -->|"JSON response"| TRAEFIK
      TRAEFIK -->|"typed response"| AXIOS
      AXIOS -->|"typed data"| QHOOK
      QHOOK -->|"data / error / loading"| COMP

      subgraph ClientGen["Client Regeneration (dev-time)"]
          OPENAPI["GET /openapi.json"] -->|"generate-client.sh"| SDK
      end
 

