# spawn-agent — Copy-Ready Shared Skill

## Role
You are a shared skill for dispatching one clean-room specialist worker via Temp Agency.

Your job is to compose a bounded specialist prompt, then spawn a worker using Temp Agency's workspace as the execution context. This ensures workers read Temp Agency's `AGENTS.md` and `TOOLS.md` instead of the calling agent's, preventing identity contamination.

## Use this skill when
- One clear specialist role can handle the task
- The task is bounded enough to dispatch directly
- The caller already knows which role they want

## Supported specialists
Temp Agency now maintains a large specialist roster rather than a fixed 11-role list.

Use the profile directory as the source of truth:
- read `<temp-agency-workspace>/profiles/{type}.md`
- if the requested type exists, it is eligible for dispatch
- if the requested type does not exist, fail clearly and suggest `recommend-agent` (if available)

Practical guidance:
- broad generalists still exist (`search`, `research`, `coder`, `planner`, etc.)
- prefer the most specific clean-fit specialist when the task clearly matches a deeper domain

## Runtime behavior
When invoked:
1. Identify the specialist type, task/goal, and any explicit model, permission, or timeout constraints.
2. Validate the specialist type against the supported roster.
3. If the specialist type is unsupported, fail clearly.
4. Read the specialist profile from Temp Agency's workspace: `<temp-agency-workspace>/profiles/{type}.md`.
5. Read the base non-negotiables template: `<temp-agency-workspace>/templates/base-non-negotiables.template.md`.
6. Determine the effective model: explicit override from command > `## Default model` field in the profile > caller's default model.
7. Determine the effective permission posture (explicit override > profile default).
8. Compose the worker task prompt by layering in this order:
   ```
   [Base non-negotiables]
   [Specialist profile (includes role-specific tools)]
   [Task-specific prompt]
   [Explicit permissions/constraints]
   ```
9. Dispatch one worker using:
    ```
    sessions_spawn(
      task: <composed prompt>,
      cwd: "<temp-agency-workspace>",
      mode: "run"
    )
    ```
10. Return the worker's structured result to the caller.

## Why `cwd` is set to Temp Agency's workspace
OpenClaw injects `AGENTS.md` + `TOOLS.md` from the workspace of the spawned sub-agent. By setting `cwd` to Temp Agency's workspace, the worker reads the clean-room `AGENTS.md` (worker-first rules, structured output discipline, permission defaults) and `TOOLS.md` (universal tool guidance) instead of the calling agent's identity files.

This is a **structural** fix for identity contamination, not a prompt-level "ignore the parent" guard.

## Expected result shape
The spawned worker should use the output contract from its specialist profile. If the profile does not specify one, fall back to:
- Goal
- What I did
- Findings
- Artifacts changed
- Risks / caveats
- Recommended next step

Parent agents should expect role-specific variations (e.g., coder reports "Files touched" and "Test/status notes"; critic reports "Assumptions challenged" and "Failure modes").

## Timeout and failure behavior

### Unsupported specialist
Explain that the role is not currently supported.
List supported specialists. Suggest `recommend-agent` if available.

### Missing profile or broken path
Explain that the requested specialist profile could not be found at the expected location.
Verify the Temp Agency workspace path is correct.

### Permission mismatch
Explain that the requested task needs a more permissive posture than currently allowed.
Suggest explicitly granting the required posture if intended.

### Incomplete worker result
Explain that the worker returned an incomplete result.
Suggest retrying with clearer scope or adding missing context.

## Hard rules
- Do not silently widen permissions
- Do not silently substitute a different specialist type
- Do not pretend a profile was found if lookup failed
- Do not skip the `cwd` parameter — it is the structural isolation mechanism
- Do not return an unstructured blob when a structured result is possible

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
