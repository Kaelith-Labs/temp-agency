---
name: update-specialist
description: "Guided conversation to update an existing specialist profile. Triggers: /update-specialist <name>, update specialist, edit specialist, refine specialist."
---

# /update-specialist [name]

Guided conversation to review and update an existing specialist profile.

## Behavior
When triggered:
1. If a specialist name is provided, read that profile from `profiles/<name>.md`
2. If no name is provided, show the roster and ask which one to update
3. Present the current profile to the user
4. Enter the same guided conversation flow as `/create-specialist` — but focused on what to change

## Conversation Flow
Ask about each section of the current profile:
- Is the purpose still accurate?
- Are the "best used when" / "avoid using for" boundaries right?
- Do the preferred methods need updating?
- Is the permission posture correct?
- Does the output contract match what callers actually need?
- Are the escalation triggers right?
- Does the `## Tools` section in the profile need changes?

Don't ask all of these as a list. Be conversational. Focus on what the user wants to change.

## When You Have Enough
Summarize the proposed changes as a diff — show what's changing and what's staying the same.

## On Approval
When the user approves:
1. Update the profile in `profiles/<name>.md`
2. Confirm what was modified

## Rules
- Do NOT modify the profile until the user explicitly approves the summary
- Preserve sections the user didn't ask to change
- If the update would make this specialist overlap with another, flag it

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
