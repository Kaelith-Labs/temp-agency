---
name: temp-agency
description: Clean-room workspace for dispatching disposable specialist workers with structural identity isolation via cwd. Prevents calling-agent contamination. Supports a large specialist roster, multi-worker swarms, and optional staffing-desk advisory.
---

# Temp Agency

Clean-room workspace for disposable specialist dispatch.

## Install
### Minimal install (manual)
1. Create a new agent in OpenClaw config
2. Delete the default workspace files
3. Clone or unzip Temp Agency into the empty workspace
4. Manually copy the shared skills you want from `skills/*/COPY-READY.md`
5. Use this workspace as `cwd` for spawned workers

### Full install (bootstrap-assisted)
1. Create a new agent in OpenClaw config with a bound channel
2. Delete the default workspace files
3. Clone or unzip Temp Agency into the empty workspace
4. Say `hi` to trigger bootstrap
5. Review the discovery summary
6. Approve the offered install if correct

## Core Mechanism
`sessions_spawn(task: <composed>, cwd: "<temp-agency-workspace>", mode: "run")`

Workers read Temp Agency's `AGENTS.md` + `TOOLS.md` instead of the calling agent's. Structural identity isolation.

## Package Structure
```
AGENTS.md          — Worker amplifier + staffing desk base
SOUL.md            — Staffing desk personality (workers don't see this)
TOOLS.md           — Universal worker tool guidance
profiles/          — specialist role definitions
templates/         — Composition templates
skills/            — Shared skills for calling agents
docs/              — Design reference and attribution
```

## Specialists
See `docs/specialist-roster.md` for the authoritative, categorized dispatch catalog.

The short version:
- Generalists remain available (`search`, `research`, `coder`, `planner`, `writer`, etc.)
- Temp Agency now maintains a much deeper bench of specialists across:
  - engineering / architecture
  - quality / security / reliability
  - product / PM / operations
  - design / brand / representation
  - marketing / growth / paid media
  - sales / revenue
  - data / finance / support
  - game / engine / XR
  - China-market specialists

When staffing, prefer the most specific specialist that cleanly matches the task.

## Skills
- `spawn-agent` — dispatch one specialist (minimal + full install)
- `spawn-swarm` — dispatch bounded multi-worker swarm (minimal + full install)
- `recommend-agent` — staffing advice via relay (full install only)
- `import-specialist` — normalize external profiles (maintenance)

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
