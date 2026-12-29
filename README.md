<h1 align="center">KOJ</h1>

<p align="center">A self-hosted contest and problem-archive platform for IIIT Kottayam.</p>

<p align="center">
  <a href="https://koj-livid.vercel.app"><strong>Live demo</strong></a> ·
  <a href="docs/user-guide.md">Contestant guide</a> ·
  <a href="docs/problem-setter-guide.md">Setter guide</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="#quick-start">Quick start</a>
</p>

<p align="center">
  <a href="./.github/readme/hero.webp">
    <img src="./.github/readme/hero.webp" width="100%" alt="KOJ problem workspace showing the Two Sum statement and sample cases beside a Python code editor and submit controls" />
  </a>
</p>

KOJ (Kottayam Online Judge) is a contest hosting platform with an integrated problem archive built for IIIT Kottayam. Contestants register, solve problems, submit code, and get persisted verdicts. Problems and contests live in Neon Postgres, while judging runs in a separate FastAPI service so untrusted code never executes inside the web app.

The public archive keeps practicing open after events end. Contest problems move from draft to active to published, so each contest adds reusable problems to the college's own archive instead of disappearing after the scoreboard closes.

## What you get

- **Problem archive.** Search and filter published problems by difficulty and topic, inspect acceptance rates, read statements, and submit practice solutions.
- **Contest arena.** Browse upcoming, active, and finished contests; register for events; enter the timed arena; and inspect final standings.
- **Seven-language judging.** Python, C, C++, Java, Go, Rust, and JavaScript are supported through the isolated judge service, with per-problem time and memory limits and configurable sandbox backends.
- **Codeforces-style workspace.** CodeMirror with language templates, sample-case runs, custom stdin tests, and recent-submission verdicts streamed live while you work.
- **ICPC standings.** Ranking uses solved count descending and penalty ascending, with first-to-solve badges, problem balloon colors, search, and a final-60-minute scoreboard freeze.
- **Roles for real operations.** Clerk handles sign-in; `contestant`, `setter`, and `admin` roles separate practice, problem/contest authoring, and platform administration. Setters can manage their own problems and contests; admins manage users, metrics, and global publishing.
- **Durable verdict history.** Submissions and per-case results persist in Postgres, the archive stays available between contests, and judge failures are surfaced instead of being misreported as contestant errors.

## How it works

```text
Browser (Next.js 16 + React 19 + Tailwind v4)
  → Route Handlers (auth, validation, Drizzle ORM) → Neon Postgres
  → Clerk Organizations → contestant / setter / admin access
  → FastAPI judge service (shared secret) → Docker or rlimit sandbox
  → verdict persisted → SSE status updates + optional Upstash Redis events
```

- **Web and data.** The Next.js App Router serves pages and API routes. Drizzle ORM talks to Neon Postgres; problem statements, test cases, contests, registrations, submissions, and user roles share one schema.
- **Judging.** Next.js inserts a pending submission, calls the FastAPI `/judge` endpoint with a shared internal secret, receives per-case results and a verdict, and persists them. The FastAPI service is intentionally a second process.
- **Sandboxing.** The Docker backend runs compilation and each test case in fixed, server-controlled containers: no network, read-only root filesystem, non-root user, dropped capabilities, seccomp profile, PID/memory/CPU limits, bounded output, and forced cleanup. The `rlimit` backend uses host toolchains with process limits and is intended only for trusted local development; it does not isolate the filesystem or network like Docker.
- **Real-time updates.** Submission and contest event routes stream status changes over Server-Sent Events. Upstash Redis is optional for standings caching and verdict fan-out; without it, the app reads from Postgres.

Full design details, including schema and route behavior, are in [docs/architecture.md](docs/architecture.md) and [docs/features.md](docs/features.md). Some notes in those files describe earlier milestones; the code in `app/`, `lib/`, and `api/` is authoritative.

## Quick start

Requirements: Node.js 20+, Python 3.11+, a Neon Postgres database, and Clerk keys. Docker is recommended for isolated judging.

### 1. Web app

```bash
npm install
cp .env.example .env.local
npm run db:migrate
npm run db:seed
npm run dev
```

Open `http://localhost:3000` and check `http://localhost:3000/api/health` for database connectivity. Fill in `.env.local` before starting:

```env
DATABASE_URL=postgresql://...
FASTAPI_URL=http://127.0.0.1:8000
JUDGE_INTERNAL_SECRET=<shared secret>
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...
CLERK_SECRET_KEY=sk_...
CLERK_WEBHOOK_SECRET=whsec_...
# Optional: Upstash Redis for standings cache and verdict events
REDIS_URL=
REDIS_TOKEN=
```

Use `npm run db:generate` to create migrations, `npm run db:push` for direct schema pushes in development, and `npm run db:studio` to inspect data.

### 2. Judge service

In a second terminal:

```powershell
cd api
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements-dev.txt
```

Create `api/.env` (or export the same variables) with the shared database and judge settings:

```env
DATABASE_URL=postgresql://...
JUDGE_INTERNAL_SECRET=<same value as .env.local>
FASTAPI_HOST=127.0.0.1
FASTAPI_PORT=8000
```

Then start it:

```powershell
uvicorn app.main:app --reload --port 8000
```

Check `http://127.0.0.1:8000/health` and `http://127.0.0.1:8000/docs`. To use the Docker sandbox, ensure Docker is running, provision [api/seccomp-koj.json](api/seccomp-koj.json) as `/etc/koj/seccomp-koj.json` on the judge host, and pre-pull the language images configured by `JUDGE_DOCKER_IMAGE_*`. If Docker is unavailable, `/judge` fails closed with an infrastructure error rather than running code unsandboxed.

## Scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` / `npm start` | Production build and start |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | TypeScript check |
| `npm test` | TypeScript and Python unit tests |
| `npm run db:generate` | Generate SQL migrations from `db/schema.ts` |
| `npm run db:migrate` | Apply migrations to `DATABASE_URL` |
| `npm run db:push` / `db:studio` | Development schema push / Drizzle Studio |

## Documentation

- [Project overview](docs/overview.md) · [Features](docs/features.md) · [Stack](docs/stack.md)
- [Architecture](docs/architecture.md) · [Testing](docs/testing.md) · [Glossary](docs/glossary.md)
- [Contestant guide](docs/user-guide.md) · [Problem setter guide](docs/problem-setter-guide.md)
- [UI design notes](docs/ui-design.md)
- [Judge service README](api/README.md)

Some architecture documents still reference older status notes; verify current behavior against the code and `npm test`. Never commit `.env.local`, `api/.env`, or other secrets. No license file is included in this repository.
