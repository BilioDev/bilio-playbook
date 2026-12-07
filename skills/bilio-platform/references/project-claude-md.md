# Template: the project's `CLAUDE.md`

Every project repo has one at its root. Claude Code reads it automatically in that repo, so it holds the project facts every agent needs. Keep it under 80 lines and keep it current: a pull request that changes a command updates this file.

```markdown
# <Project name>

<One line: what it is and for whom.>

This repo follows Bilio's playbook (skills bilio-way, bilio-quality, bilio-platform, bilio-docs).

## Repos and branches
- Base repo: <owner>/<repo> (agents: read only)
- Bot fork: <bot-account>/<repo> (agents push here; git remote `fork`)
- Pull requests: tasks into `staging`; releases `staging` → `main` (DevOps)

## Commands
- Install: `npm ci`
- Run locally: `npm run dev` → http://localhost:<port>
- Tests: `npm test` · end-to-end: `npm run test:e2e`
- Lint and types: `npm run lint` · `npm run typecheck`
- Build: `npm run build`
- Database: `npm run db:migrate` · seed: `npm run db:seed`

## Structure
- `src/<…>`: <what lives where>
- `docs/`: needs, architecture, decisions, risks, runbook, releases

## Environments
| Env | URL | Branch |
|---|---|---|
| Production | https://<app>.bilio.dev | main |
| Staging | https://staging-<app>.bilio.dev | staging |
Health: `/health`

## Conventions
- <naming, folder rules, state management, styling, i18n>

## Never
- Edit a migration that already ran; commit `.env`; add a dependency without saying why in the pull request.
```
