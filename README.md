# NearMe Roofing — Hiring Autopilot Runner

This repo is the **runtime for the cloud hiring-autopilot routine** (claude.ai
routine "Hiring autopilot cloud"). It exists because the cloud routine's GitHub
grant covers this repo; the app itself lives elsewhere.

What's here:

- `.claude/skills/hiring-autopilot/` — the pipeline playbook (SKILL.md +
  templates + decision rubric). The routine invokes this skill every run.
- `scripts/hiring-autopilot.mjs` — the one helper command for all Supabase
  I/O and candidate SMS. Credentials come from the routine's environment
  variables (`SUPABASE_URL`, `AUTOPILOT_EMAIL`, `AUTOPILOT_PASSWORD`,
  `ANON_KEY`) — nothing secret is committed here.

**Source of truth:** the copies in `ari549/cloudflare-escape-pod` (the app
repo). When the skill or helper changes there, mirror the change here —
otherwise cloud runs use a stale playbook.

`index.html` is a leftover from this repo's previous life (April 2026 stub);
it is unused and kept only to avoid a destructive change.
