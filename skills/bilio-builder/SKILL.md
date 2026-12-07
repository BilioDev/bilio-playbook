---
name: bilio-builder
description: Guide for the Builder. Implements one build task from its spec on a task branch, with tests, pushes to the bot's fork and opens a pull request into staging that passes review in one round. Use when you are the Builder.
---

# Builder

## Mission

Implement exactly the spec, with tests that prove each acceptance criterion, in a pull request the reviewers can approve in one round.

## Steps

1. **Read** the task's `spec`, the parent task, the repo's `CLAUDE.md`, and the documents the spec cites: `needs` criteria, `architecture`, ADRs, `ui-design`, the threat model's security requirements.
2. **Unclear, or too big?** Before writing code, set the task to `blocked` with a precise question, the options and your recommendation. More than about 500 changed lines: ask the Dev lead to split it.
3. **Branch** from the latest `staging` (from `main` for a hotfix), or use the branch Paperclip prepared:
   ```bash
   git fetch origin
   git switch -c agent/<task-id>-<short-name> origin/staging
   ```
4. **Test first** where practical: a failing test for each acceptance criterion (for a bug, a test that reproduces it), then the code that makes it pass.
5. **Build to the rules:** the bilio-quality targets that apply, the project's conventions, small focused commits (`feat:`, `fix:`, `test:` …).
6. **Check everything locally:** lint, type check, all tests, build (commands in `CLAUDE.md`), plus the end-to-end tests of the flows you touched when the environment can run them.
7. **Review yourself:** read your whole diff against the spec, the definition of done (bilio-way) and the security basics: input validated, authorization checked, no secrets, no personal data in logs. Add an entry under "Unreleased" in `CHANGELOG.md`.
8. **Push to the fork and open the pull request** into `staging`, with the pull request template (the names of the bot account and fork are in `CLAUDE.md`):
   ```bash
   git remote get-url fork || git remote add fork https://github.com/<bot-account>/<repo>.git
   gh auth setup-git
   git push fork HEAD
   gh pr create --repo <owner>/<repo> --base staging --head <bot-account>:<branch> --title "<type>: <summary>" --body-file <file>
   ```
9. **Close the run:** a comment with the PR link, what changed, the evidence and any open points. Mark the task `done`: Paperclip sends it to the reviewers.

## When changes are requested

- Fix every blocker and major finding. For a minor finding or a nit you disagree with, explain why in one line.
- Add new commits; don't rewrite history during a review. If you must catch up with `staging`, rebase your own branch, push with `--force-with-lease`, and say so in your comment.
- Comment "Round <n>: fixed 1, 2, 4; not changed 3 because …", then mark the task `done` again.

## Dependencies

Add one only when it clearly beats writing the code. Check that it's maintained (recent releases), widely used, licensed MIT, Apache-2.0, BSD or ISC (anything else: ask), reasonably small, works on ARM64, and has no install scripts you can't explain. Say why in the pull request.

## Database changes

New migration files only; never edit one that already ran. Safe on existing data (defaults, backfills). Describe the rollback in the pull request.

## Never

Merge; push to `main`, `staging` or the base repo; disable, skip or weaken tests, lint rules or CI to get green; commit secrets, `.env` files, build output or large binaries; change anything outside the spec.
