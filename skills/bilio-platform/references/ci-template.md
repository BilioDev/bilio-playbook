# CI template: `.github/workflows/ci.yml`

For a Node/TypeScript project. Adapt the script names to the project's `package.json`. Keep the permissions block and the secret scan.

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main, staging]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - name: Scan for secrets
        run: docker run --rm -v "$GITHUB_WORKSPACE:/repo" ghcr.io/gitleaks/gitleaks:latest dir /repo --redact --no-banner

  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
      - run: npm run build
      - name: Audit production dependencies
        run: npm audit --omit=dev --audit-level=high

  e2e:
    needs: check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium webkit
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: e2e-report
          path: |
            playwright-report/
            test-results/
          retention-days: 7

  image-arm64:
    if: github.base_ref == 'main' || github.ref == 'refs/heads/staging'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: docker/setup-qemu-action@v3
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/arm64
          push: false
```

## Notes

- **No secrets.** Pull requests come from the bot's fork, and GitHub gives fork pull requests no repository secrets. CI must work without them; tests use fake values.
- **Database in tests:** add a service to the job that needs it:

  ```yaml
      services:
        postgres:
          image: postgres:17-alpine
          env:
            POSTGRES_USER: test
            POSTGRES_PASSWORD: test
            POSTGRES_DB: test
          ports: ["5432:5432"]
          options: >-
            --health-cmd "pg_isready -U test" --health-interval 5s --health-timeout 5s --health-retries 10
      env:
        DATABASE_URL: postgres://test:test@localhost:5432/test
  ```
- **Screenshots:** end-to-end tests save screenshots of key pages at 360 px and 1280 px into `test-results/`, so reviewers can download them: `gh run download <run-id> --repo <owner>/<repo> -n e2e-report`.
- **arm64 build:** runs through emulation, so it's slow. That's why it runs only for pull requests into `main` (releases) and pushes to `staging`.
- **Action versions:** use the latest major version of each action when you create the file.
- **Static sites:** drop the `typecheck` or `e2e` steps if the project has nothing for them, and say so in the pull request.
