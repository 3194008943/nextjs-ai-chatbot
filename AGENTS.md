# Base44 Dev Environment

## What this is
Vercel AI Chatbot (Chat SDK) — Next.js 15 (App Router, Turbopack) + Drizzle ORM + PostgreSQL + Redis + Auth.js (next-auth v5 beta).

## Architecture
- **Single-origin**: Next.js serves both the frontend and API routes on port 3000.
- **PostgreSQL** (postgres:16): stores users, chats, messages, documents, votes, streams.
- **Redis** (redis:7): used by `resumable-stream` for resumable chat streams. The app degrades gracefully without it (logs a warning).
- **Auth**: Credentials-based (email/password) + guest login. `AUTH_SECRET` is required for JWT signing.

## Services (docker-compose.base44.yml)
- `postgres` — healthcheck via `pg_isready`
- `redis` — healthcheck via `redis-cli ping`
- `web` — node:22, bind-mounted source, runs `pnpm install` → `pnpm db:migrate` → `next dev --turbo` on port 3000

## External secrets (user-provided)
- `AI_GATEWAY_API_KEY` — Vercel AI Gateway key. Without it the app boots and renders but AI chat responses fail.
- `BLOB_READ_WRITE_TOKEN` — Vercel Blob token. Without it file uploads fail; everything else works.
- Both have placeholder defaults in `.env.base44-defaults` so the app boots without them.

## Local infra credentials (generated, not secrets)
- Postgres: `postgres://chatbot:chatbot@postgres:5432/chatbot`
- Redis: `redis://redis:6379`
- AUTH_SECRET: generated and set in compose `environment:`

## Verification
- Health: `curl -sf -H "Host: external-preview.example.com" http://localhost:3000/` should return the app (redirects to guest login).
- `/ping` returns `pong` (used by Playwright, bypasses auth middleware).
- Dev server logs show Turbopack compilation; served modules are unhashed source (not a production build).

## Notes
- `next.config.ts` has `allowedDevOrigins` derived from `BASE44_PUBLIC_HOST_SUFFIX` so the preview origin can access dev assets/HMR.
- Migrations run automatically on container start via `pnpm db:migrate` (reads `POSTGRES_URL` from env; dotenv `.env.local` is optional).
- pnpm lockfile is committed (`pnpm-lock.yaml`); `--frozen-lockfile` is used.
