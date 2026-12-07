# Release v<X.Y.Z>: <project>, <date>

> Task: <link> · Release PR: <link> · Staging test report: <link>

## For users
<Plain language, in the users' language if they will read it: what's new, what's fixed.>

## Changes
- feat: <…> (#<PR>)
- fix: <…> (#<PR>)

## Data and configuration
<Migrations and their effect on existing data. New environment variables (names) to set in Coolify production **before** merging.>

## Before merging (Bilal)
- [ ] Run a backup (when data changes)
- [ ] Set the new environment variables in Coolify production
- [ ] Merge the release-prep PR into `staging` (if any), then the release PR into `main` with a merge commit

## Rollback
<How: Coolify → the production app → redeploy the previous deployment. Database: the down migration, or restore from the backup taken before the release (steps in the runbook).>

## After the release (DevOps)
- [ ] `/health` returns 200
- [ ] Key pages return 200 and show the new version
- [ ] Kuma shows the monitor up
- [ ] Read-only smoke test passes

## Known issues
- …

## Message to clients (draft: Bilal sends it)
<Short, friendly, in the client's language.>
