---
name: roster
description: "Display the current specialist roster with details. Triggers: /roster, show roster, list specialists, what specialists."
---

# /roster

Display the current specialist roster.

## Behavior
When triggered:
1. Read `docs/specialist-roster.md` first — this is the authoritative dispatch catalog.
2. Read all files in `profiles/`.
3. For each profile, extract: name, purpose, default permission posture.
4. Present a clean table for quick scanning.
5. After the table, present category-aware notes and any dispatch-relevant inconsistencies.

The key rule: this command is not only for display — it should help Temp Agency and humans understand which specialist to send for which task shape.

## Output Format

```
## Specialist Roster (X specialists)

| Specialist | Purpose | Permission |
|-----------|---------|-----------|
| search | Fast retrieval and source gathering | read-only |
| coder | Bounded code implementation or inspection | inspect-only |
| ... | ... | ... |
```

## Additional Checks
After showing the roster, also report:
- Whether every profile has a `## Tools` section
- Whether every profile is represented in `docs/specialist-roster.md`
- Whether the high-level roster text in `README.md` and `AGENTS.md` is stale relative to the actual catalog
- Any inconsistencies found (profile exists but missing from catalog, weak description, stale docs, etc.)

## Dispatch Quality Requirement
The roster must contain robust-enough descriptions that a staffing/advice command can reliably choose a specialist.
Flag any specialist whose roster entry is too vague to answer:
- what it is for
- when to use it
- when NOT to use it
- what it should be preferred over

## Rules
- Read-only — this command never modifies anything
- If inconsistencies are found, recommend running `/audit` to fix them

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
