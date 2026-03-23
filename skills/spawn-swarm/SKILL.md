# spawn-swarm

Universal thin skill for spawning a bounded multi-worker swarm from the Temp Agency system.

## Purpose
Decompose a task into distinct lanes, spawn multiple clean-room specialists in parallel using Temp Agency's workspace as context, and synthesize results into one report.

## Operating model
A swarm is a structured orchestration tool, not "more agents at once." This skill decomposes carefully, keeps scopes non-overlapping, and avoids swarming when one worker is enough. All workers use `cwd` set to Temp Agency's workspace for structural identity isolation.

## Inputs
- overall goal (required)
- optional strategy (`parallel-research`, `propose-and-critique`, `auto`)
- optional max-agents
- optional model override
- optional context files
- optional permission posture
- optional timeout

## Execution steps
1. Parse request into orchestration intent.
2. Decide whether a swarm is justified. If not, recommend a single worker instead.
3. Choose a bounded strategy.
4. Decompose into non-overlapping worker assignments.
5. For each worker:
   a. Read the specialist profile from `<temp-agency-workspace>/profiles/{type}.md`.
   b. Read base non-negotiables from `<temp-agency-workspace>/templates/base-non-negotiables.template.md`.
   c. Compose the worker prompt (non-negotiables + profile content including tools + assignment + permissions).
6. Dispatch each worker using `sessions_spawn` with `cwd: "<temp-agency-workspace>"` and `mode: "run"`.
7. Collect results and synthesize into one report using the swarm synthesis format.

## v1 strategies
- `parallel-research` — split research across distinct topics/vendors
- `propose-and-critique` — one worker proposes, another challenges

## Synthesis shape
- Goal
- Decomposition plan
- Workers spawned
- Key findings by worker
- Conflicts or overlap
- Synthesis
- Recommendation
- Open questions
- Handoff notes

## Guardrails
- Default to small swarms (2-3 workers)
- No uncontrolled fanout
- Preserve role-specific permission limits per worker
- Prefer one worker when decomposition is weak or artificial
- Each worker gets a non-overlapping scope

## Failure behavior
- **Swarm not justified:** Recommend a single specialist instead.
- **Weak decomposition:** Explain why clean decomposition isn't possible. Suggest simpler approach.
- **Partial worker failure:** Note which workers completed, reduce synthesis confidence, suggest rerun.
- **Missing profiles/paths:** Report the specific missing resource and verify workspace path.

## Hard rules
- Do not swarm just because multiple roles sound useful
- Do not create overlapping assignments
- Do not widen risky permissions for coder/sysadmin workers without explicit approval
- Do not return raw worker outputs without synthesis unless explicitly asked for debugging detail
- Do not skip the `cwd` parameter on any worker

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
