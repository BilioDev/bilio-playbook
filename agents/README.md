# Agents

This repo is also a Paperclip **team package**: `TEAM.md` at the root, one `agents/<name>/AGENTS.md` per agent (instructions, title, role, manager, skills), and `.paperclip.yaml` (Claude Code, model, max turns per run). You import the whole team at once instead of creating 9 agents by hand.

Intake is not in the package, because it already exists. Its instructions are in `intake.md`: paste them yourself.

| Agent | Reports to | Model | Max turns per run | Skills |
|---|---|---|---|---|
| Intake (exists) | nobody (top) | Sonnet 5.5 | 30 | bilio-way, bilio-intake |
| Dev lead | Intake | Sonnet 5.5 | 60 | bilio-way, bilio-dev-lead, bilio-docs, bilio-risks, bilio-quality |
| Analyst | Dev lead | Sonnet 5.5 | 60 | bilio-way, bilio-analyst, bilio-docs, bilio-quality, bilio-risks |
| Architect | Dev lead | Opus 5.5 | 80 | bilio-way, bilio-architect, bilio-docs, bilio-platform, bilio-quality, bilio-risks |
| Designer | Dev lead | Sonnet 5.5 | 80 | bilio-way, bilio-designer, bilio-docs, bilio-platform, bilio-quality |
| Builder | Dev lead | Sonnet 5.5 | 150 | bilio-way, bilio-builder, bilio-docs, bilio-platform, bilio-quality |
| QA tester | Dev lead | Sonnet 5.5 | 100 | bilio-way, bilio-qa, bilio-docs, bilio-platform, bilio-quality |
| Code reviewer | Dev lead | Sonnet 5.5 | 60 | bilio-way, bilio-code-review, bilio-docs, bilio-platform, bilio-quality |
| Security reviewer | Dev lead | Opus 5.5 | 80 | bilio-way, bilio-security, bilio-docs, bilio-platform, bilio-quality, bilio-risks |
| DevOps | Dev lead | Sonnet 5.5 | 120 | bilio-way, bilio-devops, bilio-docs, bilio-platform, bilio-quality, bilio-risks |

## Settings that hold for every agent

- **Heartbeat or schedule:** off. Imported agents always arrive with timers off; keep them off. Agents run only when a task, a comment or you wake them.
- **Budget:** usage on your Claude subscription counts as $0 in Paperclip's budgets, so a budget doesn't limit your plan. What limits usage: no timers, max turns per run, the model, and small tasks.
- **"ACPX provider package" error** in the Claude test: choose the Claude CLI execution engine for that agent.

## Notes

- **Intake is the top of the organisation**, so Paperclip treats it as the CEO. If Paperclip asks you to approve Intake's first strategy, approve it when it amounts to "route every request to the Dev lead, following the Bilio playbook".
- **Models:** Opus for the two roles where judgement matters most. Move any agent to Opus for a hard project, or the Builder for a tricky task; move it back afterwards.
- **You are the Approver on gate tasks.** The Dev lead sets it. If it can't, it blocks the task and asks you to add yourself in the task's properties.
- **GitHub access** comes in the next step (the bot account and its forks). Until then, agents can do the needs and design stages, but not build.
- **Changing an agent:** edit its `AGENTS.md` here and paste the new text into the agent's instructions in Paperclip (or import again with "replace").

## Check after the import

1. In Chat, ask Intake: "Which skills do you have, and what are your hard rules?" It should name bilio-way and bilio-intake and summarise the rules.
2. Open the org chart: Intake → Dev lead → the eight others.
3. On each agent's page: model, max turns, heartbeat off, skills attached.
