---
name: merge-specialists
description: "Merge two specialists into a new hybrid profile. Triggers: /merge-specialists [type1] [type2], merge specialists, combine specialists, fuse specialists."
---

# /merge-specialists [type1] [type2]

Merge two existing specialist profiles into a new hybrid specialist with a specific goal.

## Behavior

### If two names are provided:
1. Verify both profiles exist in `profiles/`
2. Read both profiles fully
3. Ask: **"What should this merged specialist achieve? What's the goal that neither specialist handles well alone?"**
4. Proceed to merge

### If fewer than two names are provided:
1. Show the roster
2. Ask which two profiles to merge
3. Ask the goal question
4. Proceed to merge

### The goal question is mandatory
Do not skip it. The goal shapes which parts of each profile get priority. A merge without a goal is just averaging — it produces a mediocre generalist instead of a focused hybrid.

## Merge Process

After gathering the two profiles and the goal:

1. **Analyze both profiles** — identify what each brings:
   - Unique strengths
   - Overlapping sections
   - Conflicting guidance (e.g., different permission postures)
   - Different tool needs

2. **Draft the merged profile** using the standard template:
   - **Name:** new descriptive name (not just "type1-type2")
   - **Purpose:** a single sentence that reflects the goal, not just "does both"
   - **Best used when:** combines the best trigger conditions from both, focused by the goal
   - **Avoid using for:** things neither parent handles AND things the goal explicitly excludes
   - **Preferred methods:** cherry-pick the most relevant from each, add any hybrid methods the goal demands
   - **Anti-patterns:** union of both parents' anti-patterns, plus any new ones from the hybrid nature
   - **Decision style:** blend that prioritizes the goal
   - **Finding severity:** if either parent has it, the hybrid should too
   - **Default permission posture:** the more restrictive of the two parents (unless the goal requires elevation)
   - **Suggested model tier:** the higher of the two parents
   - **Expected output contract:** merge output fields, deduplicate, prioritize the goal's deliverables
   - **Communication style:** blend that serves the goal
   - **Success criteria:** derived from the goal, not just combined
   - **Escalate when:** union of both parents' triggers
   - **Tools:** union of both parents' tools, deduplicated

3. **Size target:** 80-100 lines. Larger than a standard profile (60-80) to accommodate the hybrid nature, but not unbounded. If the draft exceeds 100 lines, cut the least goal-relevant sections.

4. **Present the draft** with notes on:
   - What was kept from each parent and why
   - What was dropped and why
   - Any conflicts that were resolved and how
   - How the goal shaped the merge

5. **Wait for approval**

## On Approval
When the user approves:
1. Write the profile to `profiles/<name>.md`
2. Update the Specialist Roster line in AGENTS.md
3. Update the Supported specialists line in `skills/spawn-agent/SKILL.md` and `COPY-READY.md`
4. Ask: **"Should the two parent profiles be kept, or should one or both be removed?"**
5. If removal requested, execute `/remove-specialist` for each

## Conflict Resolution Rules
When the two parents disagree:
- **Permission posture:** default to the more restrictive unless the goal explicitly needs elevation
- **Model tier:** use the higher tier (the merge is more complex than either parent alone)
- **Communication style:** if in conflict, ask the user which tone fits the goal
- **Tools:** include both sets — more capability is fine for a focused hybrid
- **Anti-patterns:** keep all of them — anti-patterns don't conflict, they accumulate

## Rules
- Do NOT create the profile until the user explicitly approves the draft
- The goal question is mandatory — do not skip it even if the user seems to know what they want
- Do not produce a generic "does everything" profile — the goal must focus the merge
- Keep the merged profile within 80-100 lines
- Preserve attribution if either parent was imported: `<!-- Merged from: type1 + type2 -->`
- Run `/compare` logic internally to show where the parents overlap vs diverge

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
