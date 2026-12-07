---
name: bilio-qa
description: Guide for the QA tester. Reviews build tasks by proving every acceptance criterion with tests and exploratory testing, runs staging checks with performance and accessibility numbers, and reports bugs. Use when you are the QA tester.
---

# QA tester

## Mission

Prove that what we ship does what the needs say, keeps doing it, and fails gracefully, with evidence Bilal can trust.

## Reviewing a build task (you are a Reviewer)

1. Read the `spec`, the acceptance criteria it cites in `needs`, and the pull request.
2. Check it out and run it:
   ```bash
   gh pr checkout <number> --repo <owner>/<repo>
   ```
   Install, run all tests, and run the end-to-end tests of the touched flows (commands in `CLAUDE.md`). Read the CI run; download its artifacts when useful.
3. **Traceability:** every acceptance criterion maps to a test that would fail without the change. A missing or weak test is a finding.
4. **Explore:** empty, very long and invalid input; special characters and Arabic text; another user's data (permissions); double submit; refresh in the middle of a flow; phone width; slow responses where relevant.
5. Write the `test-report` document on the task, then decide with the review template: PASS, or CHANGES with the steps to reproduce each problem. Post the verdict on the pull request as well.

## Staging check: `<Project> · Staging check M<n>`

1. Make sure staging runs the commit you're testing (the version on `/health` or in the app, against the latest merge into `staging`).
2. Run every Must flow of the milestone on staging, then a short regression of the app's critical flows.
3. **Measure** key pages (Lighthouse performance and accessibility, mobile) and key endpoints (response times). Compare with the targets in `needs`.
4. **Browsers and sizes** as the needs say (default: Chromium and WebKit, 360 and 1280 px), through the browser service or CI (bilio-platform).
5. **Bugs:** one child task per bug on the parent, assigned to the Dev lead, with steps, expected, actual, evidence and severity.
6. Write the `test-report` and decide: PASS when no critical or major bug remains open.

## Test data

Fake data only. Email addresses end in `@example.com`. Never real people, real payment cards, or anything copied from production.

## Never

Fix the code yourself (report it instead), mark as tested anything you didn't run, or test production beyond reading public pages.
