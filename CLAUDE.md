# Postiz SaaS — Project Guide for Claude

## Project Overview

This project is a self-hosted social media management SaaS built on top of a fork of
[Postiz](https://github.com/gitroomhq/postiz-app). The fork is extended with:

1. **AI Copywriting** — Anthropic Claude API for generating and refining post copy
2. **AI Image Generation** — Google Gemini 2.5 Flash (`gemini-2.5-flash-preview-04-17`) via the Nano Banana approach
3. **Client Portal** — A shareable, read-only weekly content calendar with commenting, approval, and change-suggestion workflows
4. **Buffer API Export** — Optional publish destination alongside the native integrations

Owner: **RodGutierrezBasualto** | Stack: TypeScript · Next.js · NestJS · Tailwind CSS · Prisma · PostgreSQL

---

## GitHub Setup

### One-time fork (run this manually in your terminal)

```bash
gh repo fork gitroomhq/postiz-app --clone --remote --fork-name postiz-saas
cd postiz-saas
git remote add upstream https://github.com/gitroomhq/postiz-app
```

The fork lives at: `https://github.com/RodGutierrezBasualto/postiz-saas`

To pull upstream updates later:
```bash
git fetch upstream
git merge upstream/main
```

---

## Architecture Reference

The repo is a **pnpm monorepo** (no Nx/Turborepo — plain pnpm workspaces).

```
apps/
  backend/        # NestJS 10 REST API  (port 3001)
  frontend/       # Next.js 16 + React 19 + Tailwind + Mantine  (port 3000)
  orchestrator/   # Temporal.io worker — durable scheduling
  extension/      # Browser extension (Vite + webextension-polyfill)
  commands/       # Admin CLI tools

libraries/
  nestjs-libraries/
    src/
      database/   # Prisma schema + generated client
      auth/       # JWT, OAuth providers
      integrations/
        social/   # One file per platform (twitter.provider.ts, linkedin.provider.ts, …)
                  # All extend SocialAbstract
      ai/         # ← NEW: claude.service.ts, image-generation.service.ts go here
```

### Key technologies

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16, React 19, Tailwind CSS 3, Mantine UI |
| Backend | NestJS 10, Prisma 6, PostgreSQL 17 |
| Scheduling | Temporal.io (durable workflows, survives restarts) |
| Cache / WS | Redis 7, Socket.io |
| AI (existing) | LangChain, OpenAI SDK, Mastra |
| Payments | Stripe |
| Storage | AWS S3 / Cloudflare R2 |
| Email | Resend |
| Monitoring | Sentry, PostHog |

---

## Extension Points — File-by-File Plan

### 1. Claude AI Copywriting

**Goal:** Let users generate or rewrite post copy using Claude.

| Action | Path |
|--------|------|
| Create service | `libraries/nestjs-libraries/src/ai/claude.service.ts` |
| Register in module | `libraries/nestjs-libraries/src/ai/ai.module.ts` |
| Add backend endpoint | `apps/backend/src/posts/posts.controller.ts` — new `POST /posts/generate-copy` |
| Wire service | `apps/backend/src/posts/posts.service.ts` |
| Add frontend UI | `apps/frontend/src/components/posts/GenerateCopyButton.tsx` |

`claude.service.ts` pattern — mirror the existing OpenAI service:
```typescript
import Anthropic from '@anthropic-ai/sdk';

@Injectable()
export class ClaudeService {
  private client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

  async generateCopy(prompt: string, context: string): Promise<string> {
    const message = await this.client.messages.create({
      model: 'claude-sonnet-4-6',
      max_tokens: 1024,
      messages: [{ role: 'user', content: `${context}\n\n${prompt}` }],
    });
    return (message.content[0] as { text: string }).text;
  }
}
```

### 2. Gemini 2.5 Flash Image Generation (Nano Banana)

**Goal:** Generate images from text prompts using Gemini's image output.

| Action | Path |
|--------|------|
| Create service | `libraries/nestjs-libraries/src/ai/image-generation.service.ts` |
| Add backend endpoint | `apps/backend/src/media/media.controller.ts` — new `POST /media/generate` |
| Add frontend UI | `apps/frontend/src/components/media/GenerateImageButton.tsx` |

SDK: `@google/generative-ai` — use model `gemini-2.5-flash-preview-04-17` with image generation enabled.

### 3. Client Portal

**Goal:** Shareable link for clients to view, comment, and approve posts.

| Action | Path |
|--------|------|
| Backend module | `apps/backend/src/client-portal/client-portal.module.ts` |
| Controller | `apps/backend/src/client-portal/client-portal.controller.ts` |
| Service | `apps/backend/src/client-portal/client-portal.service.ts` |
| Share-token auth guard | `apps/backend/src/client-portal/share-token.guard.ts` |
| Prisma model | `libraries/nestjs-libraries/src/database/prisma/schema.prisma` — add `ClientPortalToken` |
| Frontend route | `apps/frontend/src/app/client-portal/[token]/page.tsx` |
| Weekly calendar view | `apps/frontend/src/components/client-portal/WeeklyCalendar.tsx` |
| Comment / approval UI | `apps/frontend/src/components/client-portal/PostCard.tsx` |

Auth: generate a time-limited signed token (JWT or random UUID stored in DB) scoped to an organization. No login required for clients.

Post states relevant to portal: `QUEUE`, `PUBLISHED`, `DRAFT` — add `PENDING_APPROVAL` and `CHANGE_REQUESTED`.

### 4. Buffer API Export

**Goal:** Add Buffer as an optional publish destination alongside native integrations.

| Action | Path |
|--------|------|
| Create provider | `libraries/nestjs-libraries/src/integrations/social/buffer.provider.ts` |
| Register provider | `libraries/nestjs-libraries/src/integrations/social/social.integrations.ts` |
| Add OAuth flow | Extend existing OAuth callback in `apps/backend/src/integrations/` |

`buffer.provider.ts` must extend `SocialAbstract` and implement `post()`, `authenticate()`, `refreshToken()`.

Buffer API base URL: `https://api.bufferapp.com/1/`

---

## Development Rules

- **TypeScript only** — no plain `.js` files
- **No secrets in git** — use `.env` with `.env.example` as the template; never commit `.env`
- **Docker images** — always build with `platform: linux/amd64` (target: GCP Cloud Run)
- **Naming conventions** — camelCase for variables/functions, PascalCase for classes/interfaces, kebab-case for filenames (follow existing Postiz conventions)
- **Existing patterns first** — before adding a new service or utility, check `libraries/nestjs-libraries/src/` for something reusable
- **No speculative abstractions** — build what the task requires, nothing more

---

## Required API Keys

Obtain these and add to `.env` (never commit):

| Variable | Where to get it |
|----------|----------------|
| `ANTHROPIC_API_KEY` | https://console.anthropic.com |
| `GOOGLE_AI_API_KEY` | https://aistudio.google.com |
| `BUFFER_CLIENT_ID` | https://developer.buffer.com |
| `BUFFER_CLIENT_SECRET` | https://developer.buffer.com |

Postiz native keys (see `.env.example` in the fork):
`DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_BUCKET_NAME`,
`STRIPE_SECRET_KEY`, `RESEND_API_KEY`, `NEXT_PUBLIC_BACKEND_URL`, `BACKEND_INTERNAL_URL`, etc.

---

## Local Development Setup

```bash
# 1. Clone your fork
git clone https://github.com/RodGutierrezBasualto/postiz-saas
cd postiz-saas

# 2. Install dependencies
pnpm install

# 3. Set up environment
cp .env.example .env
# Edit .env — fill in all required values

# 4. Start infrastructure (Postgres, Redis, Temporal)
docker compose -f docker-compose.dev.yml up -d

# 5. Run database migrations
pnpm prisma migrate dev

# 6. Start all apps in dev mode
pnpm dev
```

### Dev URLs

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:3001 |
| Temporal UI | http://localhost:8080 |
| pgAdmin | http://localhost:5050 |
| RedisInsight | http://localhost:8001 |

---

## GCP Deployment (Cloud Run)

- **Region:** `australia-southeast1`
- **Services:** one Cloud Run service per app (`frontend`, `backend`, `orchestrator`)
- **Images:** build with `--platform linux/amd64`, push to Artifact Registry
- **Database:** Cloud SQL (PostgreSQL 17), private IP
- **Cache:** Memorystore for Redis
- **Secrets:** Secret Manager — never bake secrets into images

Example build + push:
```bash
docker build --platform linux/amd64 -t australia-southeast1-docker.pkg.dev/PROJECT_ID/postiz/backend:latest apps/backend
docker push australia-southeast1-docker.pkg.dev/PROJECT_ID/postiz/backend:latest
```

---

## Step-by-Step Onboarding for New Claude Sessions

When starting a new session in the fork repo (`postiz-saas/`), run through these steps in order:

1. Read this file (`CLAUDE.md`) first
2. Check `apps/` and `libraries/nestjs-libraries/src/` for existing patterns before writing new code
3. Read `.env.example` to understand required configuration
4. For any new feature, identify the extension point from the table above before writing code
5. Run `pnpm build` to verify the codebase compiles before and after changes
6. Never push to `main` directly — use feature branches and PRs
