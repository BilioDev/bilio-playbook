# Review verdict

Used by the Code reviewer, QA tester, Security reviewer and Designer. Post it as the comment of your decision on the task (in the same update as the status), and as a comment on the pull request so Bilal sees it on GitHub.

````markdown
## <Code | QA | Security | Design> review, round <n>: PASS | CHANGES | BLOCKED

**In one line:** <the verdict and the main reason>

### Findings
| # | Severity | Where | Problem | Suggested fix |
|---|---|---|---|---|
| 1 | major | `src/api/orders.ts:42` | | |

Severity: **blocker** and **major** must be fixed before PASS · **minor** should be fixed, can be a follow-up task · **nit** optional.

### What I checked
- …

### Commands run
```
$ …
```

### For Bilal (G3)
<One line: what he should know before merging, or "nothing special".>
````

## Verdict rules

- **PASS:** no blocker or major finding. List minor ones and nits; they don't block.
- **CHANGES:** at least one blocker or major finding. Each one says what to change and where.
- **BLOCKED:** the decision isn't yours to make (a risk to accept, a change of scope, a disagreement after 3 rounds). Set the task to `blocked` and explain what Bilal or the Dev lead must decide.
- Each round reviews the whole change again, briefly, and checks that the previous findings were really fixed.
