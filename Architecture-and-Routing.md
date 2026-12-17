# Architecture & Routing

How `yaxgate` structures its Express application, route factories, request utilities, response payloads, and error handling.

## Architectural Overview

`yaxgate` is built around explicit modules and small, composable factories rather than monolithic route files:

- **Application bootstrap (`src/app.ts`)** — Creates and configures the Express `Application` instance, attaches middleware and parsers, mounts routers, and registers fallback/error handlers at the end of the middleware chain.
- **Route factories (`src/routes/`)** — Functions such as `createRootRouter` and `createSystemRouter` return configured Express `Router` instances, keeping route definitions modular and easy to extend with future feature modules.
- **Middleware (`src/middleware/error.middleware.ts`)** — Centralizes unmatched-route (`404 Not Found`) handling and unhandled error responses (`500 Internal Server Error`).
- **Types (`src/types/http.ts`)** — Defines `HttpStatus` constants, status code types, and shared response contracts.
- **Utilities (`src/utils/request.ts`)** — Houses request-focused helpers such as `resolveDomainName`.

## Request & Routing Flow

Requests move through `src/app.ts` in a deterministic order:

1. **Core middleware & parsers** — JSON/body parsing and favicon handling run before route matching.
2. **Router mounting (`src/routes/index.ts`)** — Top-level routers are mounted onto the Express app:
   - Root router (`createRootRouter`) handles `/` with a domain-aware greeting.
   - System router (`createSystemRouter`) handles `/health` for service health checks.
   - Future feature routers (such as **Integer-as-a-Service**) can be mounted cleanly alongside existing routes.
3. **404 fallback (`notFoundHandler`)** — Any request that does not match a registered route falls through to the 404 handler.
4. **Central error handler (`errorHandler`)** — Errors passed via `next(err)` or thrown synchronously in middleware/routes are caught here and formatted consistently.

## Response & Status Conventions

Endpoints use `HttpStatus` from `src/types/http.ts` rather than magic status numbers and return structured JSON payloads containing a `code` field alongside status/message/data fields as appropriate.

Example shape for standard JSON responses:

```json
{
  "code": "OK",
  "status": 200,
  "message": "Service is healthy"
}
```

Example shape for error responses (`404` / `500`):

```json
{
  "code": "NOT_FOUND",
  "status": 404,
  "error": "Route not found"
}
```

_(Adjust field names in the examples above to match the exact response type definitions in `src/types/http.ts`.)_

## Domain Resolution (`resolveDomainName`)

`src/utils/request.ts` provides `resolveDomainName` so root and diagnostic responses can determine the target/request domain consistently instead of duplicating header/host parsing logic inside route handlers.

## Adding a New Feature Module

When adding a new feature module (such as **Integer-as-a-Service**):

1. Define any domain-specific types and response payloads (reusing `HttpStatus` and the `code` convention).
2. Create a dedicated router factory under `src/routes/` (e.g., `createIntegerRouter`).
3. Register the router in `src/routes/index.ts`.
4. Document the new endpoints in the wiki (e.g., `API-Integer-Service.md`) and link it in `_Sidebar.md` and `Home.md`.
