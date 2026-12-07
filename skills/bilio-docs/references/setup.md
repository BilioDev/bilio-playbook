# Setup checklist: <project>

> For Bilal. Version <n> · Prepared by DevOps · Task: <link>
> Agents never do these steps: they need access agents don't have. Values marked `<secret>` are created by Bilal and stored only in Coolify and Bitwarden.

## Before the foundation task
- [ ] GitHub: create `<owner>/<repo>` (private) with an initial commit on `main`, then a `staging` branch from it
- [ ] GitHub: give the bot account read access; the bot forks the repo
- [ ] GitHub: allow workflows on pull requests from forks, without secrets

## After the foundation pull request is merged
- [ ] Server: create data folders
  ```bash
  <commands>
  ```
- [ ] Coolify, production: new resource from `<owner>/<repo>`, branch `main`, build pack Docker Compose, compose file `/deploy/compose.coolify.yaml`
  - Environment variables: `<NAME>` = <what it is; `<secret>` if secret>
- [ ] Coolify, staging: same repo, branch `staging`, compose file `/deploy/compose.staging.yaml`
  - Environment variables: <list>
- [ ] Caddy: add the two site files, then reload
  ```
  <site files>
  ```
- [ ] Cloudflare: DNS for `<app>.bilio.dev` and `staging-<app>.bilio.dev`; Access application for staging (your email, plus the server's IP)
- [ ] Kuma: monitors for `https://<app>.bilio.dev/health` and `https://staging-<app>.bilio.dev/health`
- [ ] Backup: add this line to the backup script, after the first deploy
  ```bash
  <line>
  ```

## How to check it worked
<Commands or URLs and the expected result for each step.>
