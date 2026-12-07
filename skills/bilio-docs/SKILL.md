---
name: bilio-docs
description: Templates and writing rules for every Bilio project document (needs, architecture, ADR, UI design, threat model, risk register, plan, task spec, setup checklist, pull request, review, test report, gate packet, release notes, runbook, incident report). Use whenever you write or update one of these documents.
---

# Documents

## Rules

- Start from the template in `references/`. Keep its headings; write "N/A: <reason>" instead of deleting a section.
- Drafts are Paperclip task documents (key below). The first build task copies approved documents into the repo (path below).
- Put a status line at the top: version, status, and after a gate "approved at G<n> on <date>".
- IDs never change and are never reused: `US-01` user story, `AC-01.2` acceptance criterion, `F-01` flow, `S-03` screen, `ADR-0003` decision, `R-05` risk, `SR-02` security requirement, `T07` task, `M1` milestone. Refer to IDs instead of repeating text.
- Plain English for Bilal. Text that users or clients will read is written in their language.
- Diagrams in Mermaid, in fenced code blocks.
- Short beats complete: a reader should find the decision or the result in 30 seconds.
- When a document changes after a review, add a "Changes in v<n>" list at the top.

## Templates

| Document | Task document key | Repo path | Written by | Template |
|---|---|---|---|---|
| Needs | `needs` | `docs/needs.md` | Analyst | `references/needs.md` |
| Architecture | `architecture` | `docs/architecture.md` | Architect | `references/architecture.md` |
| Decision (ADR) | `adr-NNNN` | `docs/decisions/NNNN-<title>.md` | Architect | `references/adr.md` |
| UI design | `ui-design` | `docs/ui-design.md` | Designer | `references/ui-design.md` |
| Threat model | `threat-model` | `docs/threat-model.md` | Security reviewer | `references/threat-model.md` |
| Risk register | `risks` | `docs/risks.md` | Dev lead (everyone adds) | `references/risk-register.md` |
| Plan | `plan` | `docs/plan.md` | Dev lead | `references/plan.md` |
| Task spec | `spec` | not committed | Dev lead | `references/spec.md` |
| Setup checklist | `setup` | `docs/runbook.md` (once done) | DevOps | `references/setup.md` |
| Pull request | PR description | on GitHub | Builder, DevOps | `references/pull-request.md` |
| Review | task comment + PR comment | on GitHub | Code reviewer, QA tester, Security reviewer, Designer | `references/review.md` |
| Test report | `test-report` | `docs/releases/` for staging checks | QA tester | `references/test-report.md` |
| Gate packet | closing comment of the gate task | none | task owner | `references/gate-packet.md` |
| Release notes | `release-notes` | `docs/releases/vX.Y.Z.md` | DevOps | `references/release-notes.md` |
| Runbook | none | `docs/runbook.md` | DevOps | `references/runbook.md` |
| Incident report | `incident` | `docs/incidents/YYYY-MM-DD-<title>.md` | DevOps | `references/incident.md` |
