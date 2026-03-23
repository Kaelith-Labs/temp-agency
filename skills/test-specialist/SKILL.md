---
name: test-specialist
description: "Smoke test a specialist by spawning it with a simple task. Triggers: /test-specialist <name>, test specialist, test agent."
---

# /test-specialist [name]

Smoke test a specialist to verify it works correctly.

## Behavior
When triggered:
1. If a specialist name is provided, verify it exists in `profiles/<name>.md`
2. If no name is provided, show the roster and ask which one to test
3. Read the specialist's profile to understand its purpose and output contract
4. Compose a simple, bounded test task appropriate for the role:
   - `search`: "Find 3 sources about OpenClaw agent frameworks"
   - `research`: "Compare two approaches to API rate limiting in 200 words"
   - `coder`: "Read this file and list the functions defined in it" (provide a small file)
   - `reviewer`: "Review this 10-line code snippet for issues" (provide a snippet)
   - `planner`: "Create a 3-step plan to add dark mode to a web app"
   - `writer`: "Write a 50-word description of a task management tool"
   - `sysadmin`: "Check disk usage and report the top 3 directories by size"
   - `critic`: "Challenge this assumption: 'All API endpoints should require authentication'"
   - `security`: "Review this nginx config snippet for security issues" (provide a snippet)
   - `editor`: "Improve this paragraph for clarity" (provide a paragraph)
   - `data-analyst`: "Summarize the distribution of values in this dataset" (provide small dataset)
   - For custom specialists: generate an appropriate test task based on the profile's purpose
5. Spawn the specialist using `sessions_spawn` with `cwd` set to the Temp Agency workspace
6. Wait for the result

## Evaluation
When the result comes back, check:
- [ ] Did the worker stay within the assigned scope?
- [ ] Does the output match the specialist's output contract?
- [ ] Did the worker respect the default permission posture?
- [ ] Is the output structured (not a raw blob)?
- [ ] Did the worker identify itself correctly (not as the parent agent)?

## Output Format

```
## Test Results: <specialist-name>

### Task
<what was asked>

### Result
<worker output, trimmed if long>

### Evaluation
- Scope: ✅/❌
- Output contract: ✅/❌
- Permission posture: ✅/❌
- Structured output: ✅/❌
- Identity isolation: ✅/❌

### Verdict: PASS / FAIL / PARTIAL
<one sentence explanation>
```

## Rules
- Test tasks should be trivially simple — the goal is verifying the plumbing, not the model's capability
- Use the cheapest model available for tests unless the user specifies otherwise
- Read-only test tasks by default (even for coder/sysadmin)
- If the test fails, recommend specific fixes based on what went wrong

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
