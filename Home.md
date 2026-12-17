# yaxgate Wiki

Welcome to the documentation for **yaxgate**, a modular, strictly typed TypeScript REST API built with Express.

## Overview

`yaxgate` focuses on clean separation of concerns, factory-based routing, explicit `HttpStatus` constants, and consistent JSON responses including a `code` field.

- **License:** GPL-3.0-or-later
- **Active Development Branch:** `develop`
- **Current Stage:** Foundation & routing architecture in place; upcoming work includes **Integer-as-a-Service**

## Project Structure

- `src/app.ts` — Express application setup, body parsers, favicon handling, route mounting, and fallback/error middleware wiring
- `src/routes/` — Route factories (`createRootRouter`, `createSystemRouter`, and future feature routers)
- `src/middleware/` — Shared middlewares such as `notFoundHandler` and `errorHandler`
- `src/types/` — Shared HTTP status definitions (`HttpStatus`, `HttpStatusCode`) and response types
- `src/utils/` — Request and helper utilities such as `resolveDomainName`

## Pages

- [Home](./Home)
- [Architecture & Routing](./Architecture-and-Routing) _(planned)_
- [Local Development & Workflow](./Local-Development-and-Workflow) _(planned)_
- [Integer-as-a-Service](./Integer-as-a-Service) _(next feature module)_
