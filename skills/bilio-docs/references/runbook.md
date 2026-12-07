# Runbook: <project>

> Updated <date> by DevOps

## Service
<What it does, who uses it, how critical it is (what happens if it's down for an hour).>

## Where it runs
| Environment | URL | Branch | Coolify app | Data |
|---|---|---|---|---|
| Production | https://<app>.bilio.dev | main | <name> | /home/ubuntu/<app>/ |
| Staging | https://staging-<app>.bilio.dev | staging | <name> | /home/ubuntu/<app>-staging/ |

## Configuration
| Variable | Purpose | Set in | Secret? |
|---|---|---|---|

## Deploy
Automatic when Bilal merges into the branch. Manual: Coolify → the app → Redeploy.

## Health and monitoring
- Health: `GET /health` → 200 `{"status":"ok"}`
- Kuma monitors: <names>; alerts go to Telegram

## Logs
Coolify → the app → Logs. Normal looks like: <…>. Warning signs: <…>.

## Backups and restore
- What is backed up: <database dump, folders>, nightly, kept 14 days
- Restore, step by step:
  1. …
- Last restore test: <date, result>

## Common problems
| Symptom | Likely cause | Fix |
|---|---|---|

## Rollback
<Code: Coolify → redeploy the previous deployment. Data: down migration or restore.>

## Maintenance
<Dependency updates, Node.js and PostgreSQL upgrades, cleaning old data. HTTPS certificates renew automatically through Caddy.>

## Owner
Bilal.
