# Plan: <project>

> Version <n> · Status: draft | approved at G2 on <date> · Based on needs v<n>, architecture v<n> · Task: <link>

## 1. Track
<Track and why (bilio-way §3).>

## 2. Milestones
| Milestone | What a user can do at the end | Tasks | Release |
|---|---|---|---|
| M1 | | T00–T04 | v0.1.0 |

<Milestone 1 should be usable end to end as early as possible.>

## 3. Tasks
| ID | Title | Size | Owner | Reviewers | Depends on | Stories / criteria |
|---|---|---|---|---|---|---|
| T00 | Foundation | M | DevOps | Code reviewer, Security reviewer | none | none |

Sizes: **S** up to about 200 changed lines, **M** up to about 500. Anything larger is split. Reviewers: Code reviewer and QA tester on every build task; Security reviewer when a trigger applies (bilio-quality).

## 4. Order and parallel work
<What can run in parallel, what must wait, what is the critical path.>

## 5. Test approach
| Level | What it covers | Tools |
|---|---|---|
| Unit | business rules | Vitest |
| Integration | API + database | Vitest + test database |
| End-to-end | flows F-01 … | Playwright |
| Performance | key pages and endpoints | Lighthouse, timing |
| Accessibility | key screens | Lighthouse, axe |
| Security | triggering tasks, dependencies, secrets | review, CI |

## 6. Setup Bilal must do
| What | When | Details |
|---|---|---|
| Create the repo with `main` and `staging` | before T00 | the `setup` document |

## 7. Effort and usage
<Expected number of tasks and agent runs, which tasks may need more, and when we stop to re-plan (for example: a task needs a 4th review round, or a milestone takes twice as many runs as planned).>

## 8. Top risks
<Top 3 from the register and what we'll watch.>
