# The four gates

Bilal is the only approver. Each gate is a Paperclip task with Bilal as its **Approver**. The agent who owns the task posts the gate packet (bilio-docs: `gate-packet.md`) as its closing comment and marks the task `done`; Paperclip then puts it in Bilal's inbox.

Bilal's decisions:
- **Approve:** approve the task with a short comment. It becomes `done`, and Paperclip wakes the Dev lead on the parent task.
- **Request changes:** send it back with a comment saying what to change. Paperclip returns the task to its owner.
- **Stop:** comment "stop" on the parent task. The Dev lead cancels the open tasks.

If nothing moves a few minutes after a decision, Bilal comments "continue" on the parent task: his comment wakes its owner.

## G1: Needs

| Item | Detail |
|---|---|
| Task | `<Project> · Needs (G1)`, owner: Analyst |
| Bilal reads | the packet, then the `needs` document as needed |
| Packet | 3-line summary; Must / Should / Won't; number of user stories; quality targets that differ from the defaults; questions answered and still open; top 3 risks; rough size (S, M, L or XL) |
| Bilal checks | Is this the right problem and the right users? Is the scope right, especially what we won't do? Would these acceptance criteria convince me it works? Are the targets realistic? Any concern about data, law or money? Is it worth it at this size? |
| After approval | the Dev lead starts the design |

## G2: Design and plan

| Item | Detail |
|---|---|
| Task | `<Project> · Design and plan (G2)`, owner: Dev lead |
| Bilal reads | the packet; `architecture`, `ui-design`, `threat-model` and `plan` as needed |
| Packet | the architecture in 5 lines; stack and key decisions (chosen vs rejected); main flows and screens; top security items; how each of the 7 quality targets is met; milestones and first tasks; costs (hosting, services, expected agent usage); setup Bilal must do; top 3 risks; decisions needed |
| Bilal checks | Is it the simplest design that works? Does it fit the platform (ARM64, memory, no paid service without a reason)? Is personal data handled properly? Does milestone 1 give something usable early? Can I do the setup? Is the effort acceptable? |
| After approval | the Dev lead creates the first build tasks; DevOps's setup checklist says what Bilal creates, and when |

## G3: Merge into staging (every build task)

| Item | Detail |
|---|---|
| Task | the build task, owner: Builder (or DevOps); reviewers: Code reviewer, QA tester, Security reviewer when triggered |
| Bilal reads | the pull request on GitHub and the reviewers' verdicts |
| Packet | PR link; what changed in 3 lines; acceptance criteria → tests; CI status; review verdicts; migrations or configuration changes; screenshots for UI |
| Bilal checks | Is CI green? Did every review PASS? Does it match the spec, with nothing unexpected? Are migrations safe? Anything unclear: ask before merging. |
| Bilal does | on GitHub, **Squash and merge** into `staging`; then approve the task in Paperclip ("merged") |
| After approval | Coolify deploys staging; the Dev lead creates the next task |

## G4: Release to production

| Item | Detail |
|---|---|
| Task | `<Project> · Release vX.Y.Z (G4)`, owner: DevOps |
| Bilal reads | the packet, the release notes and the release pull request (`staging` → `main`) |
| Packet | release PR link (and release-prep PR, if any); what users get; staging test report PASS; migrations and data changes; new environment variables to set first; backup step; rollback plan; monitoring ready; draft message for clients |
| Bilal checks | Was staging verified? Backup taken if data changes? New variables set in Coolify production? Is the rollback clear? Is it a good moment (not right before you're unavailable)? |
| Bilal does | merge the release-prep PR into `staging` if there is one; then merge the release PR into `main` with **Create a merge commit** (this keeps `staging` and `main` in step); then approve the task in Paperclip ("released") |
| After approval | Coolify deploys production; DevOps runs the post-release check; Bilal sends the client message, if any |

## Hotfix

When production is broken, the hotfix task has its reviewers and Bilal as Approver. Bilal squash-merges its pull request straight into `main` and approves the task. Then he merges DevOps's back-merge pull request `main` → `staging` with a merge commit.
