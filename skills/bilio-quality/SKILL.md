---
name: bilio-quality
description: Bilio's seven quality goals (maintainability, scalability, reliability, performance, security, portability, usability) with default targets, design rules, checks and the evidence each role provides. Use when writing needs or designs, planning tests, building, reviewing, testing or releasing.
---

# Quality goals

Every project sets a target for each goal in its `needs` document: start from the defaults below and change them only with a reason. The architecture says how the design meets each target, build tasks follow the rules, and reviewers check with evidence. A gate never says "quality OK" without evidence.

| Goal | French | In one line |
|---|---|---|
| Maintainability | Maintenabilité | easy to fix and change |
| Scalability | Évolutivité | easy to grow: new features, more users, more data |
| Reliability | Fiabilité | works without failures and gives correct results |
| Performance | Performance | fast and light on resources |
| Security | Sécurité | protects data and access |
| Portability | Portabilité | runs on several platforms, browsers and devices |
| Usability | Utilisabilité | easy to learn and to use |

## Maintainability

- **Default targets:** lint, format and type checks clean in CI. Core business logic covered by unit tests (aim for 80 % of lines in domain and service code; no target for glue code). Every hard-to-reverse decision has an ADR. The README explains how to run the project.
- **Rules:** follow the project's existing structure and conventions. One job per module. Names that say what things are. No duplicated logic, dead code or commented-out code. Functions short enough to read on one screen. Dependencies pinned with a lockfile. Plain code over clever code.
- **Checked by:** Code reviewer on every pull request; CI. **Evidence:** CI run, coverage summary for core code.

## Scalability

- **Default targets:** handles 10 × the expected first-year load on the shared server. A new feature touches only its own module plus wiring.
- **Rules:** stateless app containers (state lives in the database or a volume). Configuration from environment variables. Versioned database migrations; never edit one that already ran. Every list is paginated and limited. Indexes on columns used to filter, join or sort. Slow work (emails, exports, imports) runs in background jobs with retries. Clear boundaries between interface, business logic and data access.
- **Checked by:** Architect at design (data model, boundaries, growth numbers); Code reviewer (pagination, N+1 queries, migrations); QA tester runs a load test on staging only when the needs ask for one. **Evidence:** the architecture's quality table, review notes, load numbers when required.

## Reliability

- **Default targets:** every acceptance criterion has a passing test. No known critical or major bug at release. A health endpoint. Restarts lose no data. Nightly backup of all persistent data, and one restore test per project. Monthly availability 99.5 % (one server and no failover: say so honestly in the needs).
- **Rules:** validate all input at the boundary with a schema. Handle errors on purpose: users see a helpful message, logs get the context. Timeouts on every external call. Retries with backoff for calls that are safe to repeat (such as email). Transactions for multi-step writes. Graceful shutdown on SIGTERM. `/health` checks the process and the database. Structured logs to stdout, without secrets or personal data.
- **Checked by:** QA tester (test report maps every acceptance criterion to a test); Code reviewer (error paths, transactions); DevOps (health check in compose, Kuma monitor, backup line, restore steps in the runbook). **Evidence:** test report, CI, runbook.

## Performance

- **Default targets (web):** on mobile, Largest Contentful Paint ≤ 2.5 s, Interaction to Next Paint ≤ 200 ms, Cumulative Layout Shift ≤ 0.1. Lighthouse performance ≥ 90 (mobile) on key pages. API responses p95 ≤ 300 ms at expected load. Initial JavaScript ≤ 200 KB gzipped. Memory stays inside the container limit (256 MB by default).
- **Rules:** render on the server or statically where possible. Optimise images (modern formats, right size, lazy loading). No N+1 queries. Cache static files that have hashed names. Check a dependency's size before adding it. Don't load data the screen doesn't show.
- **Checked by:** QA tester measures key pages and endpoints; Code reviewer flags obvious problems. **Evidence:** measured numbers next to the targets in the test report.

## Security

- **Default targets:** no high or critical vulnerability in production dependencies (`npm audit --omit=dev --audit-level=high` or the stack's equivalent). Secret scan clean. Security reviewer PASS on every task that triggers a security review. Personal data limited to what the needs justify.
- **Rules:**
  - Authentication through a maintained library. Passwords hashed with Argon2id (or bcrypt with cost ≥ 12). Session cookies `HttpOnly`, `Secure`, `SameSite=Lax` or stricter. CSRF protection when cookies authenticate changes.
  - Authorization checked on the server for every request, deny by default. Never trust an ID sent by the client: check ownership.
  - Rate limits on login, sign-up, password reset, contact and other public forms.
  - Parameterised queries or the ORM only. Never build SQL or shell commands from input.
  - Encode output. Never render user HTML without sanitising it.
  - Uploads: size limit and allow-list of types, random file names, stored outside the web root, never executed.
  - Requests to URLs supplied by users: allow-list the hosts (server-side request forgery).
  - Secrets only from environment variables set in Coolify; `.env.example` lists names only.
  - Containers: non-root user, read-only file system, no Linux capabilities, `no-new-privileges`.
  - Errors shown to users never include stack traces or internals. Logs never include passwords, tokens or full personal data.
  - Personal data: collect the minimum, and state why, how long it's kept and who sees it; allow deletion. Morocco's law 09-08 (supervised by the CNDP) applies to Moroccan users; the GDPR applies when EU residents use the app.
- **Security review triggers:** authentication, sessions or permissions; personal data; payments; file uploads; parsing external input (imports, webhooks); requests to outside URLs; cryptography; changes to the Dockerfile, compose or CI; new dependencies with native code or install scripts.
- **Checked by:** Security reviewer (threat model at design, review of triggering tasks, first release of every project); CI audit and secret scan; Code reviewer for the basics. **Evidence:** review verdicts, CI.

## Portability

- **Default targets:** the image builds and runs on linux/arm64 (production) and linux/amd64. A developer can run the project locally from the README with Docker in 15 minutes. Works in the last two versions of Chrome, Edge, Firefox and Safari, plus iOS Safari and Android Chrome. Layouts work from 360 px wide.
- **Rules:** official multi-architecture base images; no x86-only binaries. Configuration through environment variables. No absolute host paths in code. UTF-8 everywhere. Store times in UTC and show them in the user's time zone (default Africa/Casablanca). Standard SQL through the ORM unless an ADR says otherwise.
- **Checked by:** DevOps (CI builds the arm64 image before each release); QA tester (browsers and phone sizes, on staging or in CI). **Evidence:** CI job, test report.

## Usability

- **Default targets:** a first-time user completes each main task without help. WCAG 2.2 level AA basics. Lighthouse accessibility ≥ 90. Works at 360 px and 1280 px. The languages listed in the needs (Arabic means a right-to-left layout).
- **Rules:** one main action per screen. Words users already know. Forms with visible labels, errors next to the field that say how to fix them, and input kept after an error. Designed empty, loading and error states. Full keyboard use with visible focus. Text contrast ≥ 4.5:1. Alt text for meaningful images. Touch targets at least 44 × 44 px. The same component looks and behaves the same everywhere.
- **Checked by:** Designer (flows at design; screens on staging or CI screenshots at 360 and 1280 px); QA tester (accessibility checks). **Evidence:** screenshots, accessibility results.

## Evidence at each gate

| Gate | Quality evidence |
|---|---|
| G1 | a target for each of the 7 goals |
| G2 | the architecture's table: how each target is met and how it will be checked |
| G3 | CI green; Code reviewer, QA tester (and Security reviewer) verdicts; screenshots for UI |
| G4 | staging test report with performance and accessibility numbers; arm64 build; runbook; backup and rollback ready |
