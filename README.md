# Temp Agency

A clean-room staffing desk and specialist workspace for [OpenClaw](https://github.com/openclaw/openclaw).

Temp Agency lets one persistent agent dispatch **bounded specialist workers** with structural identity isolation via `cwd`, instead of relying on prompt-only roleplay. It also optionally acts as a **staffing desk** that recommends the right specialist or swarm before execution.

> **What is OpenClaw?** An open-source AI agent platform that runs persistent agents with tools, memory, and inter-agent communication. Temp Agency is an add-on package for it.

---

## What Temp Agency does

- **Dispatches** clean-room specialists for bounded tasks
- **Prevents** calling-agent identity contamination structurally, not rhetorically
- **Provides** curated role definitions with permissions, output contracts, and tool guidance
- **Supports** both one-worker dispatch and bounded swarms
- **Acts as a staffing desk** for recommendation, import, audit, and roster maintenance

---

## Why it exists

Most agent systems fail in one of two ways:
1. the parent agent tries to do everything itself
2. spawned workers inherit too much parent identity, context, or tool posture

Temp Agency fixes both by separating:
- **staffing** — deciding who should do the work
- **worker context** — what the worker actually sees when spawned

When a worker is spawned with Temp Agency's workspace as `cwd`, OpenClaw injects Temp Agency's `AGENTS.md` and `TOOLS.md`, not the caller's. That makes the isolation **structural**.

---

## How it works

The calling agent's shared skill (`spawn-agent`) composes the worker prompt from:
1. base non-negotiables
2. specialist profile
3. task-specific prompt
4. explicit permission constraints

Then it dispatches using:

```text
sessions_spawn(task: <composed prompt>, cwd: <temp-agency-workspace>, mode: "run")
```

That means the spawned worker reads Temp Agency's worker rules instead of the caller's identity files.

---

## Specialist roster

Temp Agency now maintains a **large categorized specialist bench**.

Use these docs in order:
- **Human-facing overview:** this README
- **Authoritative dispatch catalog:** `docs/specialist-roster.md`
- **Exact role behavior:** `profiles/*.md`

### Generalist front-door roles
These are broad fallback roles when no sharper specialist clearly fits:
- `search`
- `research`
- `coder`
- `reviewer`
- `planner`
- `writer`
- `sysadmin`
- `critic`
- `security`
- `editor`
- `data-analyst`

### Major specialist categories
- **Engineering & architecture** — backend, frontend, DB, DevOps, AI, mobile, workflow, MCP, etc.
- **Quality / security / reliability** — code review, QA gatekeeping, accessibility, performance, SRE, incident response, threat detection, compliance
- **Product / PM / operations** — product strategy, sprint planning, feedback synthesis, project execution, workflow optimization, automation governance
- **Design / brand / representation** — UI, UX research, brand, image prompting, inclusive visuals, cultural intelligence, whimsy
- **Writing / communication / knowledge** — technical writing, executive summaries, books, document generation, Zettelkasten stewardship, developer advocacy
- **Marketing / growth / paid media** — SEO, AI citation, growth, social, LinkedIn/Twitter/Reddit/Instagram/TikTok, PPC, tracking, creative, programmatic
- **Sales / revenue** — outbound, MEDDPICC deal strategy, discovery coaching, sales engineering, proposals, pipeline analysis, account expansion, rep coaching
- **Data / finance / support / business ops** — analytics, finance, support, AP, sales-data pipelines
- **Identity / governance / specialized systems** — trust architecture, identity graph, Jira workflow, blockchain security, model QA
- **Game / engine / XR / platform-specific** — Unity, Unreal, Godot, Roblox, Blender, XR, visionOS, Metal, terminal integration
- **China-market specialists** — Baidu, WeChat, Weibo, Douyin, Xiaohongshu, Zhihu, Kuaishou, and related channel specialists

### Dispatch rule of thumb
Prefer the **most specific clean fit** over a broad generalist when the task clearly matches a specialist domain.

Examples:
- `code-reviewer` over `reviewer`
- `security-engineer` or `threat-detection-engineer` over `security`
- `product-manager` or `task-decomposer` over `planner`
- `analytics-reporter` over `data-analyst`
- `frontend-developer` / `backend-architect` over `coder`

---
## Human-facing roster snapshot

This is the quick browsing version.
For the full dispatch-grade descriptions, use `docs/specialist-roster.md`.

| Category | Example specialists | What they are best for |
|---|---|---|
| Generalists | `search`, `research`, `coder`, `planner`, `writer` | Broad front-door roles and fallback staffing |
| Engineering & architecture | `software-architect`, `backend-architect`, `frontend-developer`, `database-optimizer`, `devops-automator`, `mcp-builder` | Building systems, APIs, UI, data layers, infra, and agent tooling |
| Quality / security / reliability | `code-reviewer`, `qa-gatekeeper`, `api-tester`, `accessibility-auditor`, `security-engineer`, `sre`, `incident-response-commander` | Release quality, testing, appsec, observability, and incident handling |
| Product / PM / operations | `product-manager`, `sprint-prioritizer`, `feedback-synthesizer`, `project-shepherd`, `workflow-optimizer`, `automation-governance-architect` | Discovery, prioritization, execution coordination, and process design |
| Design / brand / UX | `ui-designer`, `ux-researcher`, `ux-architect`, `brand-guardian`, `inclusive-visuals-specialist`, `cultural-intelligence-strategist` | Interfaces, research, brand, representation, and design systems |
| Writing / communication | `technical-writer`, `executive-summary-generator`, `book-co-author`, `document-generator`, `developer-advocate`, `zk-steward` | Docs, executive briefs, books, devrel, and knowledge systems |
| Marketing / growth | `growth-hacker`, `seo-specialist`, `ai-citation-strategist`, `social-media-strategist`, `linkedin-content-creator`, `reddit-community-builder` | Organic growth, answer-engine visibility, content, and channel strategy |
| Paid media | `ppc-strategist`, `paid-media-auditor`, `tracking-specialist`, `ad-creative-strategist`, `paid-social-strategist`, `programmatic-buyer` | Search ads, paid social, attribution, creative testing, and media buying |
| Sales / revenue | `outbound-strategist`, `deal-strategist`, `discovery-coach`, `sales-engineer`, `proposal-strategist`, `pipeline-analyst`, `account-strategist` | Pipeline generation, qualification, demos, proposals, forecasting, expansion |
| Data / finance / support | `analytics-reporter`, `finance-tracker`, `accounts-payable-agent`, `support-responder`, `sales-data-pipeline` | Reporting, financial ops, payment ops, support, and reporting workflows |
| Identity / governance | `agentic-identity-trust-architect`, `identity-graph-operator`, `jira-workflow-steward`, `blockchain-security-auditor`, `model-qa-specialist` | Trust systems, identity, workflow governance, contract security, and model audit |
| Game / engine / XR | `game-designer`, `unity-architect`, `unreal-systems-engineer`, `godot-gameplay-scripter`, `roblox-systems-scripter`, `visionos-spatial-engineer` | Game systems, engine-specialist work, XR, Roblox, and Apple spatial computing |
| China-market specialists | `baidu-seo-specialist`, `wechat-official-account-manager`, `weibo-strategist`, `douyin-strategist`, `xiaohongshu-specialist`, `zhihu-strategist` | China-native search, social, content, and commerce ecosystems |

## Install

### Option A: Full install (recommended — staffing desk + clean-room)

This gives you a Temp Agency agent you can talk to directly AND clean-room worker dispatch.

1. **Add the agent to your OpenClaw config** (`openclaw.json`):
   ```json
   {
     "id": "temp-agency",
     "name": "Temp Agency",
     "workspace": "/path/to/workspace-temp-agency",
     "model": {
       "primary": "your-preferred-model"
     },
     "identity": {
       "name": "Temp Agency",
       "emoji": "🏢"
     }
   }
   ```
   Also add a Discord/channel binding if you want a dedicated channel.

2. **Create the workspace directory** and copy all Temp Agency files into it:
   ```bash
   mkdir -p /path/to/workspace-temp-agency
   cp -r temp-agency/* /path/to/workspace-temp-agency/
   ```

3. **Customize for your setup:**
   - Edit `USER.md` with your info
   - Edit `## Default model` in each `profiles/*.md` file with your model IDs (e.g., `anthropic/claude-sonnet-4-6`, `openai/gpt-4o`, etc.)

4. **Restart OpenClaw**, then **say `hi`** in the Temp Agency channel. It will:
   - Discover your environment
   - Show you what it found
   - Offer to install shared skills into your shared skills directory
   - Wait for your approval before writing anything
   - Give you a copy-paste command to notify your other agents

5. **Done.** Your agents can now use `/spawn-agent` and `/spawn-swarm`.

### Option B: Minimal install (clean-room only, manual)

This gives you worker dispatch without a staffing desk agent.

1. **Add the agent to your OpenClaw config** (same as above, but no channel binding needed)
2. **Create the workspace and copy files** (same as above)
3. **Customize USER.md and Default model in profiles** (same as above)
4. **Manually copy shared skills** into your shared skills directory:
   ```bash
   # Copy these from the Temp Agency workspace:
   skills/spawn-agent/COPY-READY.md      → your-shared-skills/spawn-agent/SKILL.md
   skills/spawn-swarm/COPY-READY.md      → your-shared-skills/spawn-swarm/SKILL.md
   skills/spawn-agent-command/SKILL.md    → your-shared-skills/spawn-agent-command/SKILL.md
   skills/spawn-swarm-command/SKILL.md    → your-shared-skills/spawn-swarm-command/SKILL.md
   ```
5. **Tell your agents** about Temp Agency by adding to their `TOOLS.md`:
   ```
   ### Temp Agency
   - Workspace: /path/to/workspace-temp-agency
   - Skills: spawn-agent, spawn-swarm
   - Use these skills with cwd set to the workspace path above
   ```

## Quick Reference

### Slash Commands (any agent with shared skills installed)
```
/spawn-agent <type> -- <prompt>
/spawn-agent <type> -- <model-override> <prompt>
/spawn-swarm -- <prompt>
/spawn-swarm <strategy> -- <prompt>
```

### Staffing Desk Commands (Temp Agency agent only, full install)
```
/create-specialist    /update-specialist [name]    /remove-specialist [name]
/import-specialist    /merge-specialists [a] [b]   /roster
/audit               /test-specialist [name]       /compare [a] [b]
```

## Package structure
```text
AGENTS.md          — worker amplifier + staffing desk rules
SOUL.md            — staffing-desk personality (workers do not read this)
IDENTITY.md        — agent identity
TOOLS.md           — universal worker tool guidance
USER.md            — human/context template (customize after install)

profiles/          — specialist role definitions
templates/         — worker composition templates and report formats
skills/            — shared skills to install into calling agents
  spawn-agent/       — dispatch one specialist
  spawn-swarm/       — dispatch a bounded swarm
  recommend-agent/   — ask Temp Agency for staffing advice
  import-specialist/ — normalize external specialist profiles
docs/
  specialist-roster.md — authoritative categorized dispatch catalog
  attribution.md      — inspiration and source acknowledgment
  design.md           — system design reference

```

## Inspiration
Temp Agency was inspired in part by [agency-agents](https://github.com/msitarzewski/agency-agents). See `docs/attribution.md` for details.

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
