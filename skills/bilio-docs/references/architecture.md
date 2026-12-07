# Architecture: <project>

> Version <n> · Status: draft | approved at G2 on <date> · Based on needs v<n> · Task: <link>

## 1. Summary
<5 lines: the shape of the system and the main choices.>

## 2. Context
```mermaid
flowchart LR
  user[Users] --> cf[Cloudflare] --> caddy[Caddy] --> app[<app>]
  app --> db[(PostgreSQL)]
  app --> brevo[Brevo email]
```

## 3. Components
| Component | Responsibility | Technology | Talks to |
|---|---|---|---|

## 4. Data model
```mermaid
erDiagram
  USER ||--o{ ITEM : owns
```
<Keys, indexes, unique constraints, which fields hold personal data, retention and deletion.>

## 5. Key flows
<1 to 3 critical flows, as numbered steps or a sequence diagram.>

## 6. Interfaces
| Method | Path | Who may call it | Purpose |
|---|---|---|---|

## 7. Stack
| Layer | Choice | Why | Alternative rejected | ADR |
|---|---|---|---|---|

## 8. Deployment
- Production and staging: Coolify apps, branches, addresses.
- Containers and memory limits: <list; the total must fit on the shared server>.
- Persistent data: <paths> and how it's backed up.
- Environment variables: <names only>.
- Health endpoint: `/health`.

## 9. Quality targets → design
| Goal | Target (from needs) | How the design meets it | How it will be checked |
|---|---|---|---|
| Maintainability | | | |
| Scalability | | | |
| Reliability | | | |
| Performance | | | |
| Security | | | |
| Portability | | | |
| Usability | | | |

## 10. Security summary
<Top items from the threat model, with links.>

## 11. Operations
<Logs, monitoring, backups and restore, maintenance tasks.>

## 12. Costs
| Item | Monthly cost | Note |
|---|---|---|
| Hosting on the Bilio server | 0 | shared VPS |

## 13. Decisions
<List of ADRs with one line each.>

## 14. Risks and open questions
