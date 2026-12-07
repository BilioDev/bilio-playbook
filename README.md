# Bilio playbook

How Bilio's AI dev team builds software, from a client's need to production and maintenance. Every agent in Paperclip follows it. To change how the team works, edit this repo instead of rewriting prompts.

## How it works

- The playbook is a set of **Paperclip skills** (`skills/*/SKILL.md`). Paperclip imports them from GitHub, pinned to a commit, and gives each agent the skills it needs.
- Each agent's **instructions** in Paperclip stay short (`agents/`): who it is, what it owns, which skills to follow.
- Agents never change the playbook. Only you do: push here, then refresh the source in Paperclip.

## Contents

| Skill | What it covers | Used by |
|---|---|---|
| `bilio-way` | hard rules, life cycle, tracks, the 4 gates, definition of done, how tasks move in Paperclip | every agent |
| `bilio-quality` | the 7 quality goals: default targets, rules, checks, evidence | most agents |
| `bilio-risks` | the risk register: scoring, owners, when it's reviewed | Dev lead, Analyst, Architect, Security reviewer |
| `bilio-platform` | the server, Coolify, Caddy, Cloudflare, Brevo, backups, monitoring; default stack; Dockerfile, compose, CI and CLAUDE.md templates | Architect, Builder, DevOps, reviewers |
| `bilio-docs` | templates for every document, from needs to incident report | everyone who writes a document |
| `bilio-intake` … `bilio-devops` | one detailed guide per role | that agent only |

`agents/` holds what to paste into each agent's instructions, and its settings (model, reports to, skills).

## Install

1. Create the private repo `BilioDev/bilio-playbook` and push this folder.
2. Paperclip → **Skills → Sources → Import from GitHub** → this repo → **Find skills** → select all → import.
   A private repo needs a GitHub connection in Paperclip: when GitHub asks which repositories, choose **Only select repositories → bilio-playbook**.
3. Create the agents with `agents/README.md`.
4. Then, in this order: the agents' GitHub bot account and forks, the staging pattern, the first trial.

## Change the playbook

Edit, push, then Paperclip → **Skills → Sources** → refresh this source. Until you refresh, agents keep the version they had, so the team can't change its own rules.

## What is enforced, and by what

| Rule | Enforced by |
|---|---|
| Agents can't merge or push to Bilio's repos | GitHub: the bot account only has read access; it pushes to its own forks |
| Gates | Paperclip: you are the Approver on gate tasks |
| Reviews happen | Paperclip: Reviewer stages on build tasks |
| Every run leaves a trace | Paperclip: a comment is required after each run |
| No production secrets | secrets exist only in Coolify; the Paperclip container has none |
| Production keeps priority | Docker limits on Paperclip: low CPU priority, 1.5 cores, 4 GB |
| Scope, quality, asking before guessing, no messages to clients | the skills, checked by reviewers and at the gates |

The last line depends on the agents following their instructions. Everything above it holds even if an agent doesn't.
