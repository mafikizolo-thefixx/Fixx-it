# gstack

## Setup

If you don't have gstack installed, run:

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup
```

## Usage

Use the `/browse` skill from gstack for all web browsing. Never use `mcp__claude-in-chrome__*` tools.

Available gstack skills:
- `/office-hours` — YC-style office hours / brainstorming
- `/plan-ceo-review` — CEO review of a plan
- `/plan-eng-review` — Engineering review of a plan
- `/plan-design-review` — Design review of a plan
- `/design-consultation` — Design consultation
- `/design-shotgun` — Rapid design exploration
- `/design-html` — HTML design output
- `/review` — Code review
- `/ship` — Ship workflow
- `/land-and-deploy` — Merge, deploy, and verify production
- `/canary` — Canary health check
- `/benchmark` — Benchmarking
- `/browse` — Headless browser (use this for all web browsing)
- `/connect-chrome` — Connect to Chrome
- `/qa` — Full QA run
- `/qa-only` — QA without setup
- `/design-review` — Design review
- `/setup-browser-cookies` — Set up browser cookies
- `/setup-deploy` — Configure deployment
- `/setup-gbrain` — Set up gbrain
- `/retro` — Weekly engineering retrospective
- `/investigate` — Investigate a problem
- `/document-release` — Post-ship documentation update
- `/codex` — OpenAI Codex second opinion
- `/cso` — CSO review
- `/autoplan` — Auto-generate a plan
- `/plan-devex-review` — Developer experience review
- `/devex-review` — DX audit
- `/careful` — Careful mode
- `/freeze` — Freeze the codebase
- `/guard` — Guard mode
- `/unfreeze` — Unfreeze the codebase
- `/gstack-upgrade` — Upgrade gstack
- `/learn` — Learning mode
