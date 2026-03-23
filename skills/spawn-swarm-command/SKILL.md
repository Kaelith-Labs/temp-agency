---
name: spawn-swarm-command
description: "Slash command for dispatching a Temp Agency specialist swarm. Triggers: /spawn-swarm <strategy> -- [model] <prompt>"
---

# /spawn-swarm

Dispatch a bounded multi-worker Temp Agency swarm.

## Syntax
```
/spawn-swarm -- <prompt>
/spawn-swarm <strategy> -- <prompt>
/spawn-swarm <strategy> -- <model> <prompt>
```

## Strategies
- `parallel-research` — split research across distinct topics
- `propose-and-critique` — one worker proposes, another challenges
- (omit strategy for auto-selection)

## Examples
```
/spawn-swarm -- Compare React, Vue, and Svelte for our use case
/spawn-swarm parallel-research -- Research authentication best practices for Node.js APIs
/spawn-swarm propose-and-critique -- your-provider/model-name Design a caching strategy for our API
```

## Parsing Rules
1. If a word before `--` matches a known strategy, use it. Otherwise auto-select.
2. `--` separates strategy from the rest
3. After `--`, if the first token contains `/`, treat it as a **model override**. Everything after is the **prompt**.
4. If no `/` token, the entire rest is the **prompt** and models come from each worker's profile `## Default model`.

## Execution
When this command is detected:
1. Parse strategy, optional model, and prompt per rules above
2. Read the spawn-swarm skill from shared skills
3. Follow its full execution flow (decide if swarm is justified, decompose, compose per worker, dispatch all with `cwd`)
4. Model override applies to ALL workers in the swarm. If omitted, each worker uses its profile default.

## Errors
- Unknown strategy → list available strategies
- Missing prompt → ask what the swarm should accomplish
- Missing `--` separator → remind the user of the syntax
- Swarm not justified → recommend /spawn-agent instead

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
