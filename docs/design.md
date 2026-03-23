# Temp Agency — Design Reference

## Architecture

Temp Agency is a **workspace-based** system with two modes:

### Mode A — Clean-Room Worker Context (Primary)
When another agent uses `sessions_spawn(..., cwd=<temp-agency-workspace>)`:
- Worker reads Temp Agency's `AGENTS.md` + `TOOLS.md` (structural isolation)
- Worker identity comes from the composed task prompt, not the calling agent
- Worker gets curated tool guidance and permission defaults

### Mode B — Staffing Desk (Optional)
When a user talks to Temp Agency directly:
- Acts as staffing advisor, profile maintainer, importer
- Reads `SOUL.md` for personality (workers never see this)
- Provides recommendations via structured response contract

## Why `cwd` Instead of Prompt Guards

LLMs attend to everything in context. A prompt saying "ignore the parent agent's personality" is still processed alongside that personality. The `cwd` mechanism is a **structural** fix:

- OpenClaw injects `AGENTS.md` + `TOOLS.md` from the workspace at `cwd`
- Sub-agents never see `SOUL.md`, `IDENTITY.md`, `USER.md`, or `HEARTBEAT.md`
- The calling agent's identity files are never loaded

This eliminates contamination at the context level, not the instruction level.

## Instruction Layering

Each spawned worker receives a composed prompt built from these layers (in order):

1. **Base non-negotiables** (`templates/base-non-negotiables.template.md`)
2. **Specialist profile** (`profiles/{type}.md`) — includes role-specific tools
3. **Task-specific prompt** (from the caller)
4. **Explicit permissions/constraints** (from the dispatch parameters)

Additionally, OpenClaw injects:
- `AGENTS.md` — worker-first rules, output discipline, permission defaults
- `TOOLS.md` — universal tool guidance

## Permission Model

| Specialist | Default Posture |
|-----------|----------------|
| search, research, reviewer, critic | read-only |
| planner, writer, editor | read-only (unless explicitly asked to write) |
| coder | inspect-only (unless explicit write permission) |
| sysadmin | inspect-only (unless explicit action permission) |
| security | read-only |
| data-analyst | read-only (write only for output files with permission) |

Callers grant elevated permissions explicitly in the dispatch. Workers refuse and report when permissions are insufficient.

## Install Modes

### Minimal (Clean-Room Only)
- Create agent with workspace, no channel binding
- Ships: `spawn-agent`, `spawn-swarm`, `import-specialist`
- Workers use `cwd` for structural isolation
- No staffing desk, no advisory relay

### Full (Staffing Desk + Clean-Room)
- Create agent with workspace + bound channel
- Ships: all skills including `recommend-agent`
- Direct conversation for advice, maintenance, imports
- Workers use `cwd` for structural isolation

## Customization Points

- Add specialist profiles (with tool sections) to `profiles/`
- Override model defaults via dispatch parameters
- Add report formats to `templates/`
- Add swarm strategies beyond `parallel-research` and `propose-and-critique`
- Import external specialist definitions via `import-specialist`

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
