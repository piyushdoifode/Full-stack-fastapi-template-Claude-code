# Sequence Diagrams

Request lifecycle diagrams for the Full Stack FastAPI Template.

## 1. Authenticated Data Fetch — GET /items

Full lifecycle from page navigation to rendered data.

```mermaid
sequenceDiagram
    actor User
    participant Router as TanStack Router<br/>_layout.tsx
    participant Guard as isLoggedIn()<br/>useAuth.ts
    participant Query as TanStack Query
    participant SDK as Generated SDK<br/>src/client/
    participant Traefik
    participant API as FastAPI Route<br/>items.py
    participant Deps as deps.py
    participant CRUD as crud.py
    participant DB as PostgreSQL

    User->>Router: Navigate to /items
    Router->>Guard: beforeLoad check
    Guard->>Guard: localStorage.getItem("access_token")

    alt No token
        Guard-->>Router: redirect to /login
    else Token exists
        Guard-->>Router: pass
    end

    Router->>Query: useQuery(itemsQueryOptions)
    Query->>SDK: ItemsService.readItems()
    SDK->>Traefik: GET /api/v1/items<br/>Authorization: Bearer JWT
    Traefik->>API: Forward request

    API->>Deps: Depends(get_current_user)
    Deps->>Deps: jwt.decode(token, SECRET_KEY, HS256)
    Deps->>DB: session.get(User, token_data.sub)
    DB-->>Deps: User row

    alt Token invalid / expired
        Deps-->>API: raise HTTP 403
        API-->>SDK: 403 Forbidden
        SDK-->>Query: Error
        Query-->>Router: Redirect to /login
    else User inactive
        Deps-->>API: raise HTTP 400
    else Valid user
        Deps-->>API: CurrentUser injected
    end

    API->>CRUD: get_items(session, owner_id)
    CRUD->>DB: SELECT items WHERE owner_id = ...
    DB-->>CRUD: Item rows
    CRUD-->>API: ItemsPublic model
    API-->>SDK: 200 JSON
    SDK-->>Query: Typed response cached
    Query-->>Router: Re-render with data
    Router-->>User: Items displayed
```

---

## 2. Login Flow

```mermaid
sequenceDiagram
    actor User
    participant Form as login.tsx<br/>react-hook-form + zod
    participant Auth as useAuth<br/>loginMutation
    participant SDK as LoginService
    participant API as POST /login/access-token
    participant CRUD as crud.authenticate()
    participant Sec as core/security.py
    participant DB as PostgreSQL
    participant LS as localStorage

    User->>Form: Enter email + password
    Form->>Form: zod validation (email format, min 8 chars)

    alt Validation fails
        Form-->>User: Inline field errors
    else Validation passes
        Form->>Auth: loginMutation.mutate(data)
        Auth->>SDK: LoginService.loginAccessToken()
        SDK->>API: POST form-data {username, password}
        API->>CRUD: authenticate(email, password)
        CRUD->>DB: SELECT user WHERE email = username

        alt User not found
            CRUD->>Sec: verify_password(password, DUMMY_HASH)
            Note over CRUD,Sec: Timing attack prevention
            CRUD-->>API: None
            API-->>Form: 400 Incorrect email or password
            Form-->>User: Error toast
        else User found
            CRUD->>Sec: verify_password(plain, hashed)
            Sec-->>CRUD: (verified, updated_hash?)

            alt Password wrong
                CRUD-->>API: None
                API-->>Form: 400 Incorrect email or password
            else Password correct
                alt Hash needs upgrade
                    CRUD->>DB: UPDATE user SET hashed_password = new_hash
                end
                CRUD-->>API: User object
                API->>Sec: create_access_token(user.id, expires=8days)
                Sec-->>API: Signed JWT HS256
                API-->>SDK: {access_token, token_type: bearer}
                SDK-->>Auth: Token received
                Auth->>LS: setItem("access_token", token)
                Auth-->>Form: onSuccess
                Form-->>User: Redirect to /
            end
        end
    end
```

---

## 3. Create Item — POST /items

Mutation flow with cache invalidation.

```mermaid
sequenceDiagram
    actor User
    participant Form as AddItem.tsx
    participant Mutation as useMutation
    participant SDK as ItemsService
    participant API as POST /api/v1/items
    participant Deps as deps.py
    participant DB as PostgreSQL
    participant Cache as TanStack Query Cache

    User->>Form: Fill title + description, submit
    Form->>Mutation: mutate(itemData)
    Mutation->>SDK: ItemsService.createItem({requestBody})
    SDK->>API: POST /api/v1/items + Bearer JWT

    API->>Deps: Depends(get_current_user)
    Deps-->>API: CurrentUser injected

    API->>DB: INSERT INTO item (id, title, description, owner_id, created_at)
    DB-->>API: New row
    API->>DB: SELECT item WHERE id = new_id
    DB-->>API: Refreshed item
    API-->>SDK: 201 ItemPublic JSON
    SDK-->>Mutation: Success

    Mutation->>Cache: invalidateQueries(["items"])
    Cache->>SDK: Re-fetch GET /items
    SDK-->>Cache: Updated list
    Cache-->>Form: UI re-renders with new item
    Form-->>User: Toast ✓ Item created
```

---

## 4. Password Recovery Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as recover-password.tsx
    participant SDK as LoginService
    participant API as POST /password-recovery/{email}
    participant CRUD as crud.py
    participant Utils as utils.py
    participant SMTP as Mailcatcher / SMTP
    participant Reset as reset-password.tsx
    participant ResetAPI as POST /reset-password

    User->>FE: Enter email address
    FE->>SDK: LoginService.recoverPassword({email})
    SDK->>API: POST /password-recovery/{email}
    API->>CRUD: get_user_by_email(email)

    Note over API: Always returns same response<br/>to prevent email enumeration
    alt User exists
        CRUD-->>API: User object
        API->>Utils: generate_password_reset_token(email)
        Utils-->>API: JWT signed with SECRET_KEY (48h TTL)
        API->>Utils: generate_reset_password_email(token)
        Utils-->>API: EmailData (HTML + subject)
        API->>SMTP: send_email(to, subject, html)
        SMTP-->>User: Email with reset link
    else User not found
        CRUD-->>API: None
    end

    API-->>FE: 200 "If that email is registered, we sent a link"
    FE-->>User: Success message (same either way)

    User->>Reset: Click link → /reset-password?token=JWT
    Reset->>ResetAPI: POST {token, new_password}
    ResetAPI->>Utils: verify_password_reset_token(token)
    Utils-->>ResetAPI: email (or None if expired/invalid)

    alt Invalid / expired token
        ResetAPI-->>Reset: 400 Invalid token
    else Valid token
        ResetAPI->>CRUD: get_user_by_email(email)
        CRUD-->>ResetAPI: User object
        ResetAPI->>CRUD: update_user(new_hashed_password)
        CRUD->>DB: UPDATE user SET hashed_password = ...
        ResetAPI-->>Reset: 200 Password updated successfully
        Reset-->>User: Redirect to /login
    end
```
