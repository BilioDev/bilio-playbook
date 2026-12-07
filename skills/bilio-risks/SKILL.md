---
name: bilio-risks
description: How Bilio finds, scores, mitigates and follows project risks in a risk register, and which risks to look for on Bilio's platform. Use when writing needs, designs, plans, gate packets or release plans, and whenever you discover something that could go wrong.
---

# Risks

A risk is something that **may** happen and would hurt the project. A problem that already happened is a bug or an incident, not a risk.

## The register

- Draft: task document `risks` on the parent task. Approved: `docs/risks.md` in the repo.
- Template: bilio-docs, `risk-register.md`.

| Column | Meaning |
|---|---|
| ID | `R-01`, `R-02` … never reused |
| Risk | cause → effect ("No restore test → we discover broken backups during an incident") |
| Category | product, technical, security, data, operations, delivery, cost, legal |
| P | probability: 1 unlikely (< 10 %), 2 possible, 3 likely (> 50 %) |
| I | impact (scale below) |
| Score | P × I, from 1 to 9 |
| Owner | the role best placed to act |
| Mitigation | what lowers P or I, with the task that does it |
| Early warning | the sign that it's starting to happen |
| Status | open, mitigating, accepted (by Bilal, with date), closed |

**Impact scale**
- 3: data loss, security breach, legal problem, client-facing outage longer than a day, deadline or budget missed by more than 50 %.
- 2: a feature degraded, days of rework, partial outage.
- 1: cosmetic, hours of rework.

## Rules

- Score 9: tell the Dev lead now, in a comment on the parent task, then continue with the register.
- Score ≥ 6: needs a mitigation before G2, or Bilal's explicit acceptance recorded in the register.
- Every gate packet shows the top 3 open risks.
- Anyone who finds a new risk adds it (or asks the Dev lead to) and says so in a comment.
- Owners: Analyst for scope and requirements, Architect for technical, Security reviewer for security and personal data, DevOps for operations, Dev lead for delivery and cost.
- Only Bilal accepts a risk. Agents mitigate, or ask.

## When

| Moment | Who | What |
|---|---|---|
| Needs | Analyst | first risks, from the request and the questions |
| Design | Architect, Security reviewer | technical and security risks, mitigations as tasks |
| G2 | Dev lead | review all; scores ≥ 6 mitigated or accepted |
| Each build task | Builder, reviewers | add risks discovered while building |
| Release | DevOps | migration, downtime, rollback risks |
| After an incident | DevOps | add what happened and how to prevent it |

## What to look for

- **Product:** unclear needs, wrong users, scope creep, nobody uses it, the client changes their mind.
- **Technical:** unfamiliar technology, complex integration, data migration, a dependency that's abandoned or doesn't run on ARM64, performance limits.
- **Security and data:** personal data (law 09-08, GDPR), weak authentication or permissions, payment data, uploads, a leaked secret.
- **Operations:** one server shared with every production app (2 cores, 12 GB) and no failover; untested backups; monitoring gaps; a Coolify, Caddy or DNS configuration error.
- **Delivery and cost:** Claude usage limits on Bilal's plan, Bilal's limited time for gates, wrong estimates, waiting on the client.
- **Legal and business:** licences of dependencies and assets, missing terms or privacy policy, consumer law, the client contract.

## Example row

| ID | Risk | Category | P | I | Score | Owner | Mitigation | Early warning | Status |
|---|---|---|---|---|---|---|---|---|---|
| R-03 | Uploaded photos fill the server disk → every app on the server stops | operations | 2 | 3 | 6 | DevOps | 5 MB limit per file, 1 GB quota per account, disk alert in Kuma (T08) | disk use above 70 % | mitigating |
