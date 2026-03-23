# recommend-agent

Shared skill for getting staffing advice from Temp Agency via relay.

**This skill requires the full Temp Agency install** (staffing desk agent with a bound session). If Temp Agency is not available as a running agent, this skill cannot function — use `spawn-agent` directly instead.

## Purpose
Ask Temp Agency how to staff a task before committing to a specialist or swarm.

## Operating model
This skill relays a staffing question to Temp Agency via `sessions_send` and returns the recommendation. It does not make staffing decisions locally — Temp Agency owns that logic.

## Inputs
- user's task or objective
- relevant context
- whether writes are allowed
- execution intent (advice-only or likely next step)
- optional model preference
- optional notes/constraints

## Execution steps
1. Identify the user's actual task or objective.
2. Preserve only the minimum context needed.
3. Send a staffing request to Temp Agency via `sessions_send` using the request payload format below.
4. Wait for a bounded reply.
5. Summarize the response in clean user-facing language.

## Temp Agency request payload
```text
[Temp Agency Request]
kind: recommend-agent
source: shared-skill
userGoal: <plain-language task or objective>
relevantContext: <short context summary>
writesAllowed: yes|no|unknown
executionIntent: advice-only|likely-next-step-execution|unknown
modelPreference: <model or none>
notes: <optional extra constraints>
```

## Expected response contract
Temp Agency should reply with:
- `Recommended approach`
- `Recommended specialist(s)`
- `Why`
- `Suggested model(s)`
- `Permissions`
- `Suggested next command`
- `Notes / risks`
- `Missing capability?`

## User-facing summary rules
- Do not paste raw internal routing output if a cleaner summary is possible
- Preserve caveats, risks, and next steps
- Say clearly when no agent is needed
- Say clearly when a new specialist should be created or imported

## Failure behavior

### Temp Agency not available
Explain that the staffing advisory service requires a running Temp Agency agent.
Suggest using `spawn-agent` directly if the caller already knows which specialist they need.

### Temp Agency timeout
Explain that staffing advice is not available right now.
Suggest retry or direct `spawn-agent` / `spawn-swarm` if the caller knows what they want.

## Hard rules
- Do not invent staffing recommendations locally if Temp Agency is unavailable
- Do not hide discovery failures behind vague errors
- This skill is NOT a gate before spawning — callers can always use `spawn-agent` directly

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
