# AGENTS.md

## Cursor Cloud specific instructions

### Overview

**Deegva AI** is a Next.js 16 (App Router + Turbopack) SaaS application for AI-powered image processing. Users sign up, buy credits via Stripe, and run AI image pipelines through fal.ai. It uses Bun as the package manager (`bun.lock`).

### Key commands

| Task | Command |
|------|---------|
| Install deps | `bun install` |
| Dev server | `bun run dev` (starts on port 3000) |
| Build | `bun run build` |
| Lint/format check | `npx biome ci` |
| Lint/format fix | `npx biome check --write` |

### Required environment variables

The app requires a `.env.local` file with the following variables (the dev server will crash at import time if any are missing):

- `NEXT_PUBLIC_SUPABASE_URL` — Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — Supabase anonymous key
- `SUPABASE_SERVICE_ROLE_KEY` — Supabase service role key
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` — Stripe publishable key
- `STRIPE_SECRET_KEY` — Stripe secret key
- `STRIPE_WEBHOOK_SECRET` — Stripe webhook signing secret
- `FAL_KEY` — fal.ai API key
- `BLOB_READ_WRITE_TOKEN` — Vercel Blob storage token

With placeholder values, the app compiles and serves auth pages (`/auth/login`, `/auth/sign-up`, etc.) but external service calls will fail. For full end-to-end testing, real Supabase + Stripe + fal.ai credentials are needed.

### Auth flow

Unauthenticated users are redirected to `/auth/login` by the Supabase middleware. The root `/` redirects to `/studio`, which requires authentication.

### Caveats

- There are no automated tests in this repo — `biome ci` is the only CI check.
- No root-level `middleware.ts` exists; auth redirection is handled via `lib/supabase/middleware.ts` which is imported by a Next.js middleware config (the middleware pattern matcher allows `/auth/*` paths through without auth).
- SQL migration scripts live in `scripts/` but are meant to be run directly against Supabase, not through an ORM migration tool.
