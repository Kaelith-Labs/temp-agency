---
name: remove-specialist
description: "Remove a specialist from the roster. Triggers: /remove-specialist <name>, remove specialist, delete specialist."
---

# /remove-specialist [name]

Remove a specialist profile and all its references from Temp Agency.

## Behavior
When triggered:
1. If a specialist name is provided, confirm it exists in `profiles/<name>.md`
2. If no name is provided, show the roster and ask which one to remove
3. Show what will be removed:
   - `profiles/<name>.md`
   - The specialist from the roster line in AGENTS.md
   - The specialist from the supported list in `skills/spawn-agent/SKILL.md` and `COPY-READY.md`
4. Ask for explicit confirmation before removing anything

## On Approval
When the user confirms:
1. Delete `profiles/<name>.md`
2. Remove the specialist from the Specialist Roster line in AGENTS.md
3. Remove from the Supported specialists line in `skills/spawn-agent/SKILL.md` and `COPY-READY.md`
4. Confirm what was removed

## Rules
- Do NOT remove anything without explicit confirmation
- Show the user exactly what will be deleted before doing it
- If the specialist is referenced in other files (templates, docs, etc.), flag those references
- Cannot remove if it's the last specialist in the roster — warn and refuse

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
