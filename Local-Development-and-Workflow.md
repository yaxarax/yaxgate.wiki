# Local Development & Workflow

How to run, test, format, and contribute changes locally on **yaxgate**.

## Prerequisites

- **Node.js** (ES Modules support, matching the project's runtime setup)
- **npm**
- **Git**
- Optional: **VS Code** with a REST Client extension for `.http` request files

## Getting Started

1. **Install dependencies**

```bash
npm install
```

2. **Configure environment variables**

Copy `.env.example` to `.env` and set your local values:

```bash
cp .env.example .env

```

---

Typical values:

```env
NODE_ENV=development
PORT=3000
SERVICE_NAME=yaxgate

```

3. **Start the development server**

```bash
npm run dev

```

## Scripts & Checks

Run these before committing changes to keep types, build output, and formatting clean:

```bash
# Typecheck
npm run typecheck

# Build production output
npm run build

# Start built application
npm start

# Format code with Prettier
npm run format

# Verify formatting without modifying files
npm run format:check

```

## Testing Endpoints

Local request files live under `examples/http/` (such as `examples/http/hello.http`). You can execute them directly from your editor's REST client or verify endpoints manually against your running local port.

## Git & Branch Workflow

- **`main`** — Kept clean as the stable baseline; updated via merge when a milestone or feature set is ready.
- **`develop`** — Active working branch for ongoing changes and new modules.

Typical flow on `develop`:

```bash
git checkout develop
git pull
# Make changes, run typecheck/build/format checks
git add <files>
git commit -m "feat(scope): short summary"
git push

```
