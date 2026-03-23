# spawn-agent

Universal thin skill for dispatching one bounded specialist worker from the Temp Agency system.

## Purpose
Compose a clean-room specialist worker and dispatch it using Temp Agency's workspace as context.

## Operating model
The calling agent reads the specialist profile and templates from Temp Agency's workspace, composes the full worker prompt, then spawns a sub-agent with `cwd` set to the Temp Agency workspace. This gives the worker Temp Agency's `AGENTS.md` and `TOOLS.md` instead of the calling agent's, preventing identity contamination.

## Inputs
- specialist type (required)
- task/goal (required)
- optional model override
- optional context files
- optional permission posture
- optional timeout

## Execution steps
1. Validate the specialist type against supported roster: `search`, `research`, `coder`, `reviewer`, `planner`, `writer`, `sysadmin`, `critic`, `security`, `editor`, `data-analyst`.
2. Read the specialist profile from Temp Agency's workspace: `<temp-agency-workspace>/profiles/{type}.md`.
3. Read the base non-negotiables template: `<temp-agency-workspace>/templates/base-non-negotiables.template.md`.
4. Determine the effective model: explicit override from the user > `## Default model` field in the profile > caller's default model.
5. Determine the effective permission posture (explicit override > profile default).
6. Compose the worker task prompt by layering:
   - Base non-negotiables
   - Specialist profile content (includes role-specific tools)
   - Task-specific prompt from the caller
   - Explicit permissions/constraints
7. Dispatch one worker using `sessions_spawn` with:
   - `task`: the composed prompt
   - `cwd`: Temp Agency workspace path
   - `mode`: `"run"`
   - `model`: the determined model (if overriding)
8. Return the worker's structured result to the caller.

## Why `cwd` matters
Setting `cwd` to Temp Agency's workspace means the spawned worker reads Temp Agency's `AGENTS.md` and `TOOLS.md` instead of the calling agent's. This is the structural fix for identity contamination — the worker never sees the calling agent's personality, rules, or context.

## Safety
- Unsupported specialist types must fail clearly
- Missing profiles must trigger remediation guidance
- Risky roles (coder, sysadmin) must not get write/action permission unless explicitly granted
- The worker's output contract comes from its specialist profile
- Do not silently widen permissions
- Do not silently substitute a different specialist type

## Failure behavior
- **Unsupported specialist:** Explain what is supported. Suggest `recommend-agent` if the caller is unsure.
- **Missing profile:** Explain the profile was not found at the expected path.
- **Permission mismatch:** Explain what permission is missing and what would need to be granted.
- **Worker result incomplete:** Note the incompleteness and suggest retrying with clearer scope.

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
