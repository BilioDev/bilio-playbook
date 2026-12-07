---
name: bilio-platform
description: Bilio's hosting platform and default technical stack (ARM64 server, Docker, Coolify, Caddy, Cloudflare, Brevo, backups, monitoring, GitHub flow) with the deploy, staging, CI and project-file patterns. Use when choosing a stack, designing deployment, building, writing Dockerfiles, compose or CI files, testing on staging, or reviewing infrastructure changes.
---

# Platform and stack

## What Bilio runs on

- **One server:** an Oracle Cloud VPS, ARM64 (aarch64), 2 cores, about 12 GB of memory, Ubuntu 24.04. Every production app, Coolify, monitoring and this agent team share it.
  - Every image must run on linux/arm64.
  - Memory is scarce: the default limit is 256 MB per app container. More needs a reason in the architecture.
- **Front door:** Caddy on ports 80/443 handles HTTPS, compression and security headers. Apps don't publish ports. They join the Docker network `edge` with an alias, and Caddy forwards `<name>.bilio.dev` to `<alias>:<port>`. Caddy's files belong to Bilal.
- **Deploys:** Coolify watches GitHub branches, `main` for production and `staging` for staging, using the "Docker Compose" build pack and a compose file in the repo.
- **DNS and access control:** Cloudflare. Staging and admin tools sit behind Cloudflare Access (an email code). Requests coming from the Bilio server itself are allowed to staging, so agents can test it.
- **Email:** Brevo, for transactional email. Its key lives only in Coolify. Tests and staging never email real people.
- **Monitoring:** Uptime Kuma, with Telegram alerts, plus an outside check. Every app has a health endpoint.
- **Backups:** a nightly encrypted backup to object storage, kept 14 days. Every new database or persistent folder needs a line in the backup script: DevOps proposes it, Bilal adds it.
- **Code:** GitHub. Business repos in the BilioDev organisation; personal ones on Bilal's account. Agents read repos, push only to the bot's forks, and open pull requests into `staging`.
- **CI:** GitHub Actions on every pull request: lint, type check, tests, build, dependency audit, secret scan; an arm64 image build before releases.

## Default stack for new web apps

Use it unless the architecture (with an ADR) says otherwise and Bilal approves at G2. For an existing project, keep its stack and conventions.

| Layer | Default | Notes |
|---|---|---|
| Language | TypeScript, strict mode | front and back |
| Runtime | Node.js, current LTS line | check nodejs.org when starting; pin it in the Dockerfile and `.nvmrc` |
| Web UI | Vite + React | Svelte for small PWAs; Astro for content sites |
| API | Hono on Node | |
| Validation | Zod | shared between front and back |
| Database | PostgreSQL (current major) | SQLite for small, single-server apps |
| ORM and migrations | Drizzle | |
| Authentication | Better Auth | or the project's existing library |
| Email | Brevo (SMTP or API) behind an interface | with a "log only" mode for tests and staging |
| Tests | Vitest (unit, integration), Playwright (end-to-end) | |
| Lint and format | ESLint + Prettier | or the project's existing tools |
| Container | multi-stage Dockerfile, small base image, non-root user | |

Not allowed without an ADR and Bilal's approval at G2: paid services; a new database engine; managed cloud services; Kubernetes; anything that publishes a port or needs an x86-only image; any outside service that receives personal data.

## Repo conventions

- **Branches:** `main` (production) and `staging`, changed only by Bilal's merges; task branches `agent/<task-id>-<short-name>`.
- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`), small and focused.
- **Every repo has:**
  - `README.md` (run locally) and `CLAUDE.md` (facts for agents: `references/project-claude-md.md`);
  - `.env.example` with names only, `.nvmrc`, `CHANGELOG.md` (Keep a Changelog, with an "Unreleased" section);
  - `Dockerfile`, `deploy/compose.coolify.yaml` (production), `deploy/compose.staging.yaml` (staging);
  - `.github/workflows/ci.yml` and `.github/pull_request_template.md`;
  - `docs/`: `needs.md`, `architecture.md`, `decisions/`, `ui-design.md`, `threat-model.md`, `risks.md`, `plan.md`, `runbook.md`, `releases/`, `incidents/`.
- **Versions:** SemVer, in `package.json`, `CHANGELOG.md` and `docs/releases/vX.Y.Z.md`.

## Deploy pattern

Templates for the Dockerfile and both compose files: `references/compose-template.md`. The essentials:
- Coolify runs compose from the repo root, so the build context is `.`.
- The app joins the external `edge` network with an alias; a database stays on the default network only.
- Hardening: read-only file system, `cap_drop: ALL`, `no-new-privileges`, a memory limit, a pids limit and a health check.
- Persistent data lives under absolute paths `/home/ubuntu/<app>/…` (production) and `/home/ubuntu/<app>-staging/…` (staging). Bilal creates the folders.
- Coolify passes an environment variable to the container only if the compose file references it (`${NAME}`).

## Staging pattern

- A second Coolify app on the same repo: branch `staging`, file `deploy/compose.staging.yaml`.
- Alias `<app>-staging`, address `staging-<app>.bilio.dev` behind Cloudflare Access, its own data folder.
- Seed or fake data only; never copied from production. Email in "log only" mode, or limited to Bilal's address.
- Memory: half of production's, unless a performance test needs more.

## CI pattern

Template: `references/ci-template.md`. Pull requests from the bot's forks run CI without access to repository secrets, so CI must never need one.

## Testing with a browser

Use the first that works, and say which in your report:
1. A browser service, if the environment provides one (variable `BROWSER_WS_ENDPOINT`): connect Playwright to it.
2. CI: the end-to-end job saves screenshots and reports as artifacts. Download them with `gh run download`.
3. Neither: list the exact checks for Bilal (URL, steps, what to look at) and mark them "not verified".

## Setup checklist (DevOps writes it per project, Bilal does it)

- [ ] GitHub: repo with `main` and `staging`; bot has read access and a fork; fork pull requests may run workflows, without secrets
- [ ] Coolify: production app (`main`, `deploy/compose.coolify.yaml`) and staging app (`staging`, `deploy/compose.staging.yaml`); environment variables
- [ ] Server: data folders; backup script lines
- [ ] Caddy: one site file for production and one for staging
- [ ] Cloudflare: DNS records; Access application for staging (email + the server's IP)
- [ ] Kuma: monitors for production and staging health endpoints
