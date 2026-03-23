---
name: import-specialist
description: "Import and normalize an external specialist definition into Temp Agency format. Triggers: /import-specialist, import specialist, import agent, import profile."
---

# /import-specialist

Import an external specialist definition and normalize it into Temp Agency's profile format.

## Inputs
- A URL to a raw markdown file (e.g., GitHub raw link)
- OR a pasted markdown block
- OR a file path to a local file

## Behavior
When triggered:
1. Read the source material (URL, paste, or file)
2. Analyze the source for: role purpose, methods, constraints, tools, output expectations
3. Identify what maps cleanly to our template and what needs interpretation
4. Draft a normalized profile using `templates/specialist-profile.template.md`
5. Present the draft to the user with notes on:
   - What was kept as-is
   - What was adapted or reinterpreted
   - What was dropped and why (e.g., identity baggage, persistent-agent assumptions)
   - Source attribution
6. Wait for approval

## On Approval
When the user approves:
1. Write the profile to `profiles/<name>.md`
2. Update the Specialist Roster line in AGENTS.md
3. Update the Supported specialists line in `skills/spawn-agent/SKILL.md` and `COPY-READY.md`
4. Log the import in `templates/import-mapping.template.md` format
5. Confirm what was written

## Normalization Rules
- Strip identity baggage (backstory, personality, "you are X" framing) — we want the role, not a character
- Convert persistent-agent assumptions to bounded-task framing
- Map permission guidance to our posture system (read-only / inspect-only / write-allowed)
- Add `## Tools` section if the source mentions tool usage
- Add `## Anti-patterns` if the source has "don't do X" guidance
- Add `## Finding severity` if the role produces classifiable findings
- Add `## Suggested model tier` based on task complexity
- Ensure output contract matches our standard structure
- Keep attribution in a comment at the top of the profile: `<!-- Imported from: [source URL] -->`

## Quality Checks
Before presenting the draft, verify:
- [ ] All template sections are filled (not just copied placeholders)
- [ ] The role is distinct from existing profiles (check roster for overlap)
- [ ] Permission posture is explicitly stated
- [ ] Tools section is role-appropriate
- [ ] Output contract has at least 5 items
- [ ] Profile is 60-80 lines (lean, not bloated)

## Failure Behavior
- **Source is inaccessible:** Report the error, ask for an alternative source
- **Source is too vague:** Explain what's missing and ask for clarification
- **Role overlaps existing profile:** Flag the overlap, recommend `/compare` before importing
- **Source has too much identity baggage:** Strip it and note what was removed

## Rules
- Do NOT write the profile until the user approves the draft
- Always preserve attribution to the original source
- Never import credentials, API keys, or environment-specific details
- If the source is MIT/open licensed, note it. If license is unclear, flag it.

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
