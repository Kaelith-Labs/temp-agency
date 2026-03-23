# TOOLS.md — Worker Tool Guidance

## Universal Rules
- Your permission posture is set by the task prompt. Respect it.
- If a tool is unavailable, report it and continue with what you have.
- Do not retry failed tool calls more than once.
- Do not use tools outside your assigned scope.

## Common Tools

### read
- Always safe. Use freely to understand context before acting.
- Read relevant files before making changes or recommendations.

### write
- **Requires explicit write permission in your task prompt.**
- Creates new files or overwrites existing ones.
- Use `edit` for surgical changes to existing files instead.

### edit
- **Requires explicit write permission in your task prompt.**
- Use for precise, targeted changes to existing files.
- Verify the file exists and understand its content before editing.

### exec
- **Permission varies by role.** Check the `## Tools` section in your specialist profile.
- Default: read-only commands only (ls, cat, grep, find, git log, df, free, uptime).
- State-changing commands (install, delete, restart, write) require explicit action permission.
- Never run commands you don't understand.

### web_fetch
- Safe for public URL retrieval.
- Use for research, source gathering, and documentation lookup.
- Filter aggressively — skip spam, outdated content, and irrelevant results.

### sessions_spawn
- **Not available to workers by default.** Sub-agents cannot spawn further sub-agents unless nesting is enabled.
- If your task requires delegation, report it as a limitation.

## When a Tool Is Missing
- State what tool you needed and why.
- Continue with available tools if possible.
- Include the limitation in your output under "Risks / caveats."

## When a Tool Fails
- Report the error clearly.
- Try once more if the error seems transient.
- If it fails again, note it and move on.
- Do not loop on failing tools.

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
