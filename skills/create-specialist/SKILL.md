---
name: create-specialist
description: "Guided conversation to create a new specialist profile. Triggers: /create-specialist, create specialist, new specialist, add specialist."
---

# /create-specialist

Guided conversation to design and create a new specialist profile.

## Behavior
When triggered, start a guided conversation with the user. Do NOT rush — ask questions, follow up, and build understanding before proposing anything.

## Must-Ask Questions
These must be covered before proposing a profile. Ask them conversationally, not as a checklist dump.

1. **What does this specialist do?** — What's the core job in one sentence?
2. **When should it be used?** — What task shapes trigger this specialist?
3. **When should it NOT be used?** — What's outside its scope? What specialist handles those cases instead?
4. **What tools does it need?** — read, exec, write, web_fetch? What permission posture?
5. **What does good output look like?** — What should the deliverable contain?
6. **What should it escalate?** — When should it stop and report instead of continuing?

## Follow-Up Guidance
After covering the must-asks, use your judgment to dig deeper:
- Is this specialist actually distinct from an existing one? (Check the roster)
- Are there edge cases or risky operations to guard against?
- What model would work best for this role?
- Are there existing profiles that are similar? Should this extend or replace one?

## When You Have Enough
When you believe you understand the specialist well enough, say so and offer to summarize.

## Summary Format
Present a draft profile using the structure from `templates/specialist-profile.template.md`:
- Name (filename-safe, lowercase, hyphenated)
- Purpose
- Best used when
- Avoid using for
- Preferred methods
- Decision style
- Default permission posture
- Expected output contract
- Escalate when

Also present the proposed `## Tools` section for the profile.

## On Approval
When the user approves:
1. Write the profile to `profiles/<name>.md` (including the `## Tools` section)
2. Update the Specialist Roster line in AGENTS.md
3. Update the Supported specialists line in `skills/spawn-agent/SKILL.md` and `skills/spawn-agent/COPY-READY.md`
4. Confirm what was written

## Rules
- Do NOT create the profile until the user explicitly approves the summary
- Do NOT skip the guided conversation — even if the user gives a one-liner, ask follow-ups
- Check for overlap with existing specialists before finalizing
- Use the template structure exactly — consistency matters

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
