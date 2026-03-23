---
name: spawn-agent-command
description: "Slash command for dispatching a Temp Agency specialist. Triggers: /spawn-agent <type> -- [model] <prompt>"
---

# /spawn-agent

Dispatch a single Temp Agency specialist worker.

## Syntax
```
/spawn-agent <type> -- <prompt>
/spawn-agent <type> -- <model> <prompt>
```

## Examples
```
/spawn-agent reviewer -- Review the auth module for security issues
/spawn-agent coder -- your-provider/model-name Refactor the login handler to use async/await
/spawn-agent search -- What is the latest version of React?
```

## Parsing Rules
1. First word after `/spawn-agent` is the specialist **type**
2. `--` separates the type from the rest
3. After `--`, if the first token contains `/` (like `your-provider/model-name`), treat it as a **model override**. Everything after is the **prompt**.
4. If the first token after `--` does NOT contain `/`, the entire rest is the **prompt** and the model comes from the profile's `## Default model` field.

## Execution
When this command is detected:
1. Parse type, optional model, and prompt per rules above
2. Read the spawn-agent skill from shared skills
3. Follow its full execution flow (read profile, read non-negotiables, compose, dispatch with `cwd`)
4. The model priority is: explicit override from command > `## Default model` in profile > caller's default

## Supported Types
Read the roster from Temp Agency's workspace `AGENTS.md` or check `profiles/` directory.

## Errors
- Unknown type → list supported types and suggest `/roster` via recommend-agent
- Missing prompt → ask what the specialist should do
- Missing `--` separator → remind the user of the syntax

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
