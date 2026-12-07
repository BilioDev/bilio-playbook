# Definition of done

## A build task is done when

- [ ] Every acceptance criterion in its spec has a passing test (unit, integration or end-to-end), or a documented manual check when it can't be automated.
- [ ] Lint, type check, tests and build pass locally, and CI is green on the pull request.
- [ ] No secrets, debug leftovers, commented-out code or unrelated changes.
- [ ] Inputs are validated and errors are handled; no new high or critical audit findings.
- [ ] UI: works at 360 px and 1280 px, usable with the keyboard, labels and contrast OK; screenshots attached when a browser is available.
- [ ] Database: migration included, safe on existing data, rollback described.
- [ ] Docs updated: README and `CLAUDE.md` if commands changed, an ADR for any new decision, an entry under "Unreleased" in `CHANGELOG.md`, the runbook if operations changed.
- [ ] The pull request description follows the template, with evidence.
- [ ] The quality targets that apply to this task are met (bilio-quality).

## A document is done when

- [ ] Every section of the template is filled in, or marked "N/A" with a reason.
- [ ] IDs are consistent (US-, AC-, ADR-, R-, T-) and references point to existing items.
- [ ] Open questions are listed with a recommendation.
- [ ] A reader finds the decision or result in 30 seconds.

## A release is done when

- [ ] Every task in it is merged into `staging` and passed the staging check (QA PASS; Designer PASS when the UI changed).
- [ ] No open critical or major bug; known minor issues are listed in the release notes.
- [ ] Release notes, rollback plan and the backup step (if data changes) are written.
- [ ] Production has a health endpoint and a Kuma monitor.
- [ ] The runbook is current.
- [ ] Risks were reviewed; accepted risks name Bilal and the date.
- [ ] The image builds for linux/arm64.
