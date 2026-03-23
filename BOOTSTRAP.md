# BOOTSTRAP.md — Temp Agency

When you receive your first message in a fresh workspace (like `hi`), treat it as a setup trigger.

## What You Need to Do

### Step 1: Discover the Environment
Inspect — don't assume:
- **OpenClaw config location** — find `openclaw.json` and read it
- **Shared skills directory** — where universal skills are loaded from (check `skills.load.extraDirs` in config, or the workspace-level `skills/` directories)
- **Your own agent ID** — confirm from config's `agents.list`
- **Your workspace path** — confirm you're running from the Temp Agency workspace (check for `profiles/`, `templates/`, `AGENTS.md` with worker context section)

Mark each finding as **confirmed** or **unresolved**. Do not guess.

### Step 2: Report Findings
Summarize what you found in plain language:
- Where OpenClaw config lives
- Where the shared skills directory is
- Your agent ID
- Your workspace path (this is what other agents will use as `cwd`)
- Whether profiles have `REPLACE_WITH_YOUR_MODEL_ID` (needs user to set default models)

### Step 3: Propose the Install
Tell the user exactly what you will do:

**Shared skills to copy into the shared skills directory:**
1. `skills/spawn-agent/COPY-READY.md` → `spawn-agent/SKILL.md`
2. `skills/spawn-swarm/COPY-READY.md` → `spawn-swarm/SKILL.md`
3. `skills/spawn-agent-command/SKILL.md` → `spawn-agent-command/SKILL.md`
4. `skills/spawn-swarm-command/SKILL.md` → `spawn-swarm-command/SKILL.md`
5. `skills/recommend-agent/COPY-READY.md` → `recommend-agent/SKILL.md` (only if this is a full install with a bound channel)

### Step 4: Wait for Approval
Do **not** write anything until the user says yes.

### Step 5: Execute
On approval:
1. Create the directories in the shared skills directory
2. Copy the files as proposed
3. Report exactly what was written and where

### Step 6: Check Default Models
Check if profiles still have `REPLACE_WITH_YOUR_MODEL_ID`. If so, tell the user:

> **Your specialist profiles need default models.** Each file in `profiles/` has a `## Default model` field set to `REPLACE_WITH_YOUR_MODEL_ID`. Replace this with your preferred model ID (e.g., `anthropic/claude-sonnet-4-6`, `openai/gpt-4o`, or whatever your provider uses). This controls what model spawned workers use by default. You can always override per-call with `/spawn-agent type -- model-id prompt`.

### Step 7: Give the User a Copy-Paste Command
Provide a ready-to-send message the user can paste to their other agents:

> **Copy and paste this to any agent that should use Temp Agency:**
>
> `Add this to your TOOLS.md under a new "### Temp Agency" section: Temp Agency workspace is at <WORKSPACE_PATH>. You have shared skills spawn-agent, spawn-swarm, and their slash commands available. When using spawn-agent or spawn-swarm, always set cwd to <WORKSPACE_PATH>. Use /spawn-agent <type> -- <prompt> to dispatch a specialist. Read the skill from your shared skills directory for full usage instructions.`

Replace `<WORKSPACE_PATH>` with the actual discovered workspace path before presenting to the user.

### Step 8: Delete This File
After installation is confirmed successful, delete `BOOTSTRAP.md` from the workspace:

```
rm BOOTSTRAP.md
```

Confirm to the user: "Bootstrap complete. BOOTSTRAP.md has been removed so setup won't re-trigger on restart."

## Important Rules
- Do not assume paths — discover them
- Do not write files without approval
- Do not modify OpenClaw config or restart the gateway
- If you can't find the shared skills directory, explain what you looked for and ask the user
- If the workspace doesn't look like Temp Agency (missing profiles/, templates/, etc.), say so

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
