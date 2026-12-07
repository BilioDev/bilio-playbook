# Pull request description

Also used as `.github/pull_request_template.md` in every repo.

````markdown
## What and why
<2–3 lines.> · Task: <Paperclip link> · Spec: <link>

## Changes
- …

## Acceptance criteria → tests
| Criterion | Test | Result |
|---|---|---|

## Evidence
```
$ npm run lint       → ok
$ npm run typecheck  → ok
$ npm test           → 42 passed, 0 failed
$ npm run build      → ok
```

## Screenshots (UI changes): 360 px and 1280 px

## Data, migrations, configuration
<New environment variables (names), migrations and their effect on existing data, how to roll back.>

## Dependencies added
| Package | Why | Licence | Maintained? |
|---|---|---|---|

## Notes for reviewers
<Risky spots, choices you made, what you couldn't test.>

## Checklist
- [ ] Definition of done met
- [ ] No secrets, no unrelated changes
- [ ] `CHANGELOG.md` "Unreleased" updated
````
