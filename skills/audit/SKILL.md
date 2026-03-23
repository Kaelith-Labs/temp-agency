---
name: audit
description: "Review Temp Agency workspace health and fix inconsistencies. Triggers: /audit, audit workspace, health check, system check."
---

# /audit

Review the Temp Agency workspace for consistency and health.

## Checks to Perform

### 1. Profile ↔ AGENTS.md Consistency
For every file in `profiles/`:
- Does it have a `## Tools` section within the profile?
- Is it listed in the Specialist Roster line?
- Does the roster line contain any specialists without a profile?

### 2. Profile ↔ Skill Consistency
- Does `skills/spawn-agent/SKILL.md` list every profile in its supported roster?
- Does `skills/spawn-agent/COPY-READY.md` list every profile in its Supported specialists?
- Are there any mismatches?

### 3. Profile ↔ README/SKILL.md Consistency
- Does `README.md` list every specialist?
- Does `SKILL.md` list every specialist?

### 4. Template Completeness
- Do all expected templates exist in `templates/`?
- Is any template empty or placeholder-only?

### 5. Skill Completeness
- Does every skill directory have a `SKILL.md`?
- Do shared skills (`spawn-agent`, `spawn-swarm`, `recommend-agent`) also have `COPY-READY.md`?

### 6. Core Files
- Do `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `BOOTSTRAP.md`, `README.md` all exist?
- Are any suspiciously small (<50 bytes)?

## Output Format

```
## Audit Results

### ✅ Passing
- [list of checks that passed]

### ⚠️ Issues Found
- [specific issue + recommended fix]

### Summary
X checks passed, Y issues found.
```

## Repair Behavior
If issues are found:
- Present the issues and proposed fixes
- Wait for approval before modifying any files
- On approval, fix the inconsistencies and re-run the audit to confirm

## Rules
- Read-only by default — only modifies files after explicit approval
- Be specific about what's wrong and what the fix is
- Don't silently "fix" things — always show what changed

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
