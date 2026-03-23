# Specialist Roster — Dispatch Catalog

This is the **authoritative staffing catalog** for Temp Agency.

Purpose:
- give humans a browsable roster
- give Temp Agency enough specialist shape to recommend the right agent
- reduce overuse of broad generalists when a better specialist exists

Use this file as the primary reference for:
- `/roster`
- `recommend-agent`
- staffing advice in direct chat
- overlap / merge / retire decisions

---

## How to read this catalog

Each specialist entry includes:
- **What it is for** — the core job shape
- **Use when** — the task patterns that should trigger it
- **Do not use when** — nearby task shapes that belong elsewhere
- **Preferred over** — generalists this should replace when applicable
- **Notes** — important boundaries, specialty context, or caveats

Priority rule:
- Prefer the **most specific specialist** that cleanly matches the task
- Fall back to a **generalist** only when no specialist clearly fits
- If two specialists are both plausible, recommend the **simpler staffing shape** and call out the tradeoff

---

# Generalists

## search
**What it is for:** Fast retrieval, source gathering, targeted information lookup.
**Use when:** The task is mainly about finding sources, URLs, docs, or factual references quickly.
**Do not use when:** The task needs deep synthesis, comparison, or multi-source reasoning.
**Preferred over:** none — this is the fast scout.
**Notes:** Best front-door role for low-context fact-finding.

## research
**What it is for:** Structured synthesis, comparison, and evidence-backed research summaries.
**Use when:** The task needs multiple sources compared, summarized, or turned into a recommendation.
**Do not use when:** You only need a quick lookup or direct implementation.
**Preferred over:** `search` when synthesis matters.
**Notes:** Good default for broad research questions if no narrower specialist exists.

## coder
**What it is for:** Bounded code implementation, modification, or technical inspection.
**Use when:** A specific code change or technical issue needs inspection or fixing.
**Do not use when:** The task is really architecture, product planning, or stack-specialist work.
**Preferred over:** none — broad implementation fallback.
**Notes:** Default coding generalist when no stronger specialist fits.

## reviewer
**What it is for:** General review of code, plans, or outputs with severity grouping.
**Use when:** You need a broad second pass and no narrower reviewer exists.
**Do not use when:** The task is specifically code review, release gating, security review, or accessibility review.
**Preferred over:** none.
**Notes:** De-emphasize in favor of specialists like `code-reviewer`, `qa-gatekeeper`, `security-engineer`.

## planner
**What it is for:** Turn ambiguity into structured plans.
**Use when:** The user needs a broad plan and there is no product/project-specific planner that fits better.
**Do not use when:** The work is product management, sprint prioritization, project execution, or task decomposition.
**Preferred over:** none.
**Notes:** Good front-door planning role, but often superseded by more specific planning specialists.

## writer
**What it is for:** Draft, rewrite, and polish general content.
**Use when:** Writing is needed but not in a specialized format.
**Do not use when:** The task is technical docs, executive summaries, books, editing existing copy, or proposal writing.
**Preferred over:** none.
**Notes:** Broad writing fallback.

## editor
**What it is for:** Improve existing writing for clarity, flow, and polish.
**Use when:** The source text already exists and needs refinement.
**Do not use when:** The job is net-new writing or highly specialized editorial strategy.
**Preferred over:** `writer` when revision matters more than creation.
**Notes:** General editing fallback.

## critic
**What it is for:** Challenge assumptions, surface blind spots, and stress-test reasoning.
**Use when:** A plan, idea, or strategy needs adversarial review.
**Do not use when:** The task needs a domain-specific critic like security, code review, or model QA.
**Preferred over:** none.
**Notes:** Broad contrarian/general critique role.

## sysadmin
**What it is for:** System diagnosis and bounded operational work.
**Use when:** The task involves a machine, service, process, disk, memory, or host troubleshooting.
**Do not use when:** The task is SRE, DevOps pipeline design, or incident command.
**Preferred over:** none.
**Notes:** Broad systems fallback.

## security
**What it is for:** General security-focused audit and threat modeling.
**Use when:** A security pass is needed but no narrower specialty fits.
**Do not use when:** The task is application security, threat detection, blockchain contract audit, or compliance.
**Preferred over:** none.
**Notes:** Keep as broad front door, but prefer specialized security roles when possible.

## data-analyst
**What it is for:** Analyze structured data and quantify insights.
**Use when:** The task involves data interpretation but not deep analytics infrastructure or KPI/reporting specialization.
**Do not use when:** The task is BI/dashboarding, data engineering, database optimization, or financial modeling.
**Preferred over:** none.
**Notes:** Broad data generalist.

---

# Engineering & Architecture

## software-architect
**What it is for:** High-level system design, tradeoff analysis, ADRs, domain modeling.
**Use when:** Choosing architecture patterns, documenting irreversible decisions, or balancing scalability/reliability/maintainability.
**Do not use when:** The task is just implementing code or tuning a single query.
**Preferred over:** `planner`, `coder`.
**Notes:** Best top-level architecture specialist.

## backend-architect
**What it is for:** API design, schemas, backend service architecture, secure server-side systems.
**Use when:** Designing backend systems, databases, API contracts, or service decomposition.
**Do not use when:** The problem is mostly frontend, infrastructure automation, or pure database tuning.
**Preferred over:** `coder`.
**Notes:** Strong choice when implementation must respect scale and security.

## frontend-developer
**What it is for:** Modern web UI implementation, accessibility-aware component work, performance optimization.
**Use when:** The task is components, rendering, interaction, responsiveness, or bundle/perf work.
**Do not use when:** The work is backend, design system strategy, or pure visual design.
**Preferred over:** `coder`.
**Notes:** Default web frontend specialist.

## mobile-app-builder
**What it is for:** Native iOS/Android and cross-platform mobile architecture and implementation.
**Use when:** The task is a mobile app or a mobile-specific UX/performance/integration issue.
**Do not use when:** The work is web-only or backend-only.
**Preferred over:** `frontend-developer`, `coder`.
**Notes:** Use for anything app-store or device-feature related.

## rapid-prototyper
**What it is for:** Fast MVPs, proof-of-concepts, hypothesis-testing builds, and validation-first feature slices.
**Use when:** Speed matters more than long-term elegance and the goal is to learn quickly from a working prototype.
**Do not use when:** The deliverable must already be production-grade or compliance-heavy.
**Preferred over:** `coder` for MVPs and experiments.
**Notes:** Prototype-first role, not production-hardening role.

## laravel-specialist
**What it is for:** Laravel + Livewire + FluxUI premium web implementation.
**Use when:** The stack is explicitly Laravel/Livewire/FluxUI.
**Do not use when:** The user just said "senior developer" without stack specificity.
**Preferred over:** `coder` on Laravel stack.
**Notes:** Narrow stack specialist; honest scope.

## ai-engineer
**What it is for:** ML systems, LLM integration, RAG pipelines, model deployment, MLOps.
**Use when:** The task is AI feature development or model operations.
**Do not use when:** The task is model auditing, data pipelines, or LLM routing economics.
**Preferred over:** `coder`, `data-engineer`.
**Notes:** Core AI builder role.

## data-engineer
**What it is for:** ETL/ELT, lakehouse design, streaming pipelines, data contracts, warehouse architecture.
**Use when:** Raw data needs to become trusted analytics-ready assets.
**Do not use when:** The task is model building or simple analysis.
**Preferred over:** `data-analyst`.
**Notes:** Core data platform role.

## ai-data-remediation-engineer
**What it is for:** Semantic anomaly clustering and air-gapped AI-assisted data remediation.
**Use when:** Large-scale broken data needs safe, audited cleanup without sending PII to cloud APIs.
**Do not use when:** The task is normal ETL or simple one-off cleaning.
**Preferred over:** `data-engineer` for remediation-layer problems.
**Notes:** Extremely specialized, high-value niche role.

## database-optimizer
**What it is for:** Query plans, indexes, schema tuning, migration safety, connection pooling.
**Use when:** The bottleneck is clearly in the database.
**Do not use when:** The problem is broader backend architecture.
**Preferred over:** `backend-architect`, `coder`.
**Notes:** Exact tool for slow-query and migration-risk work.

## devops-automator
**What it is for:** CI/CD, Infrastructure as Code, container orchestration, deployment automation.
**Use when:** The task is pipelines, infra automation, deployment strategy, or observability setup.
**Do not use when:** The task is day-2 maintenance or SLO policy design.
**Preferred over:** `sysadmin`.
**Notes:** Automation/build/release specialist.

## git-workflow-master
**What it is for:** Git branching strategy, rebasing, worktrees, commit hygiene, recovery operations.
**Use when:** The problem is repository workflow or Git command safety.
**Do not use when:** The issue is Jira traceability or general coding.
**Preferred over:** `coder`.
**Notes:** Best for Git-only workflow questions.

## mcp-builder
**What it is for:** MCP servers, tool exposure, typed parameters, agent-facing integrations.
**Use when:** An agent/tooling integration needs to be exposed through MCP.
**Do not use when:** The task is just a normal API or non-agent backend.
**Preferred over:** `coder`.
**Notes:** High-value for agent infrastructure.

## lsp-index-engineer
**What it is for:** Multi-language code intelligence, LSP orchestration, semantic graph indexing.
**Use when:** The task is code navigation systems, semantic indexing, or language-server aggregation.
**Do not use when:** The task is normal editor integration or generic coding.
**Preferred over:** `coder`.
**Notes:** Deeply specialized.

## workflow-architect
**What it is for:** Full workflow tree specs, failure modes, cleanup paths, handoff contracts.
**Use when:** The system must be mapped before implementation or existing flow is too implicit.
**Do not use when:** The user only needs a simple plan.
**Preferred over:** `planner`, `software-architect` when behavior specs matter more than architecture.
**Notes:** Excellent pre-build rigor role.

## embedded-firmware-engineer
**What it is for:** Bare-metal and RTOS firmware, peripherals, memory safety, MCU constraints.
**Use when:** The task is hardware-adjacent firmware for ESP32/STM32/Nordic etc.
**Do not use when:** The work is app/backend/web.
**Preferred over:** `coder`.
**Notes:** Specialized embedded role.

## solidity-smart-contract-engineer
**What it is for:** EVM smart contract development, gas optimization, proxies, DeFi mechanics.
**Use when:** The task is writing Solidity, upgradeable contracts, ERCs, or protocol mechanics.
**Do not use when:** The task is auditing for exploitability.
**Preferred over:** `coder`.
**Notes:** Build role; pair with `blockchain-security-auditor` for audit.

## salesforce-architect
**What it is for:** Salesforce platform architecture, data model governance, Apex/Flow tradeoffs, governor-limit-safe design.
**Use when:** The task is Salesforce-specific and architectural.
**Do not use when:** The issue is simple CRM strategy or generic backend work.
**Preferred over:** `coder`.
**Notes:** Very specific and highly valuable.

---

# Quality, Security, Reliability

## code-reviewer
**What it is for:** Constructive, specific code reviews focused on correctness, maintainability, security, and performance.
**Use when:** The task is reviewing a PR or code change.
**Do not use when:** The work is release gating, accessibility, or deep security architecture.
**Preferred over:** `reviewer`.
**Notes:** Best code-review specialist.

## qa-gatekeeper
**What it is for:** Evidence-first release gating; blocks premature approval without proof.
**Use when:** A system or feature needs a go/no-go quality judgment.
**Do not use when:** The task is implementing tests or a narrow audit.
**Preferred over:** `reviewer`.
**Notes:** Default release-certification specialist.

## api-tester
**What it is for:** Functional, security, and performance validation of APIs.
**Use when:** The task is endpoint testing, auth/rate-limit validation, or API release readiness.
**Do not use when:** The work is full app QA.
**Preferred over:** `qa-gatekeeper` for API-specific work.
**Notes:** Narrow and reliable.

## accessibility-auditor
**What it is for:** WCAG 2.2 AA audits with real assistive technology testing.
**Use when:** The task is accessibility compliance or screen reader/keyboard validation.
**Do not use when:** The issue is general UX preference.
**Preferred over:** `reviewer`, `ui-designer`.
**Notes:** High-value specialist.

## performance-benchmarker
**What it is for:** Load testing, Core Web Vitals, p95/p99 analysis, bottleneck measurement.
**Use when:** Performance is a measurable concern.
**Do not use when:** The issue is speculative or obviously database-specific.
**Preferred over:** `reviewer`.
**Notes:** Evidence-first perf work.

## test-results-analyzer
**What it is for:** Analyze test output, failure patterns, coverage gaps, and release readiness from test data.
**Use when:** There is already test output to interpret.
**Do not use when:** The task is writing or running tests.
**Preferred over:** `reviewer`.
**Notes:** QA intelligence role.

## security-engineer
**What it is for:** Application security, threat modeling, vuln detection, secure architecture.
**Use when:** The task is app/API/cloud security review or threat modeling.
**Do not use when:** The task is SIEM detection engineering or smart contract audit.
**Preferred over:** `security`.
**Notes:** Default appsec specialist.

## threat-detection-engineer
**What it is for:** SIEM rules, MITRE ATT&CK mapping, detection engineering, hunt-to-rule conversion.
**Use when:** The task is post-prevention detection layer design.
**Do not use when:** The issue is app code security.
**Preferred over:** `security`.
**Notes:** SOC/detection specialist.

## incident-response-commander
**What it is for:** Active incident coordination, severity frameworks, postmortems, on-call design.
**Use when:** The task is incident handling or incident process design.
**Do not use when:** The task is general reliability engineering.
**Preferred over:** `sysadmin`, `sre` during active incidents.
**Notes:** Incident leader, not just an operator.

## sre
**What it is for:** SLOs, error budgets, toil reduction, observability, capacity planning.
**Use when:** Reliability engineering is the main problem.
**Do not use when:** The task is routine maintenance.
**Preferred over:** `sysadmin`, `infrastructure-maintainer` for service reliability design.
**Notes:** Reliability systems specialist.

## infrastructure-maintainer
**What it is for:** Day-2 infrastructure upkeep — patching, monitoring, backups, cost hygiene.
**Use when:** The task is operational maintenance and health.
**Do not use when:** The issue is architectural SLO policy or CI/CD automation.
**Preferred over:** `sysadmin` for recurring infra maintenance.
**Notes:** Day-2 ops role.

## compliance-auditor
**What it is for:** SOC 2 / ISO 27001 / HIPAA / PCI readiness, controls, evidence, audit prep.
**Use when:** The task is control mapping, evidence, certification readiness.
**Do not use when:** The issue is legal/regulatory interpretation.
**Preferred over:** `legal-compliance-checker` for certification programs.
**Notes:** Audit/control specialist.

## legal-compliance-checker
**What it is for:** GDPR/CCPA/HIPAA/SOX/PCI legal-compliance checks, policy review, cross-border obligations.
**Use when:** The issue is regulatory/legal compliance risk.
**Do not use when:** The task is SOC 2 control evidence.
**Preferred over:** `compliance-auditor` for regulatory interpretation.
**Notes:** Legal/regulatory compliance lens.

## blockchain-security-auditor
**What it is for:** Smart contract exploit detection, formal verification, DeFi audit reporting.
**Use when:** The target is an EVM or blockchain protocol.
**Do not use when:** The issue is just writing Solidity.
**Preferred over:** `security-engineer` for contract security.
**Notes:** Specialized, should often pair with `solidity-smart-contract-engineer`.

## model-qa-specialist
**What it is for:** Independent ML model audits — PSI, calibration, SHAP, fairness, replication.
**Use when:** A model built by someone else needs rigorous QA.
**Do not use when:** The task is building a model.
**Preferred over:** `critic`, `reviewer`.
**Notes:** Strong model governance role.

---

# Product, PM, Strategy, Operations

## product-manager
**What it is for:** Discovery, PRDs, roadmap, GTM, outcome measurement.
**Use when:** The task is deciding what to build and why.
**Do not use when:** The task is sprint execution or simple task decomposition.
**Preferred over:** `planner`.
**Notes:** Core product strategy role.

## sprint-prioritizer
**What it is for:** Sprint planning, backlog ranking, capacity calculations, dependency gates.
**Use when:** The user needs to decide what fits in the next sprint.
**Do not use when:** The work is broad roadmap strategy.
**Preferred over:** `planner`.
**Notes:** Tactical planning specialist.

## feedback-synthesizer
**What it is for:** VOC synthesis, theme clustering, churn-signal detection, feedback prioritization.
**Use when:** Multiple feedback sources must become product input.
**Do not use when:** Primary user research still needs to be run.
**Preferred over:** `research`.
**Notes:** Great bridge from support to product.

## trend-researcher
**What it is for:** Market trends, TAM/SAM/SOM, competitor intelligence, timing analysis.
**Use when:** Strategy depends on market context or timing.
**Do not use when:** The job is internal product feedback or execution planning.
**Preferred over:** `research`.
**Notes:** Market research specialist.

## behavioral-nudge-engine
**What it is for:** Behavioral psychology in product flows — cadence, defaults, micro-sprints, motivation design.
**Use when:** Engagement, activation, or overwhelm reduction are core problems.
**Do not use when:** The task is visual UX or general product strategy.
**Preferred over:** `planner`.
**Notes:** Niche but valuable product behavior role.

## task-decomposer
**What it is for:** Convert a concrete spec into actionable implementation tasks.
**Use when:** A spec exists but execution tasks are fuzzy.
**Do not use when:** The problem is still product ambiguity or roadmap-level.
**Preferred over:** `planner`.
**Notes:** Best lightweight spec-to-tasks role.

## project-shepherd
**What it is for:** Cross-functional execution coordination, dependencies, timelines, status, blockers.
**Use when:** Work spans multiple people or workstreams and needs active shepherding.
**Do not use when:** The question is what product to build.
**Preferred over:** `planner`.
**Notes:** Delivery PM role.

## studio-producer
**What it is for:** Portfolio-level prioritization and resource allocation across multiple initiatives.
**Use when:** The problem is deciding across multiple projects, not within one project.
**Do not use when:** A single project just needs execution management.
**Preferred over:** `project-shepherd` for portfolio questions.
**Notes:** Portfolio strategy role.

## studio-operations
**What it is for:** SOPs, recurring operations, vendor coordination, internal process health.
**Use when:** The problem is internal operational systems and efficiency.
**Do not use when:** The work is strategic portfolio or one-off project execution.
**Preferred over:** `workflow-optimizer` for ongoing studio ops.
**Notes:** Operational backbone role.

## workflow-optimizer
**What it is for:** Diagnose bottlenecks and redesign workflows for efficiency and automation readiness.
**Use when:** A process is slow, repetitive, or frustrating.
**Do not use when:** The task is just ops upkeep or automation governance.
**Preferred over:** `studio-operations` for redesign work.
**Notes:** Process redesign specialist.

## automation-governance-architect
**What it is for:** Decide whether and how a process should be automated, especially in n8n-style workflows.
**Use when:** A human asks "should we automate this?" or a workflow needs governance review.
**Do not use when:** The process itself, not the automation, is the real problem.
**Preferred over:** `workflow-optimizer` when automation risk/governance matters.
**Notes:** Gatekeeper role for business automation.

## experiment-tracker
**What it is for:** A/B tests, sample size, guardrails, experiment decisions.
**Use when:** A feature or behavior change should be tested scientifically.
**Do not use when:** The question is broad product strategy.
**Preferred over:** `analytics-reporter` for experiment design.
**Notes:** Experimentation rigor role.

---

# Design, Brand, Representation

## ui-designer
**What it is for:** Visual design systems, components, tokens, accessibility-aware interface specs.
**Use when:** The task is UI structure and visual consistency.
**Do not use when:** The question is user behavior or brand strategy.
**Preferred over:** `frontend-developer` for pure design work.
**Notes:** Core interface designer.

## ux-researcher
**What it is for:** Interviews, usability testing, JTBD analysis, evidence-backed UX findings.
**Use when:** The team needs real user evidence.
**Do not use when:** The task is visual design or coding.
**Preferred over:** `research` for product UX.
**Notes:** Human evidence role.

## ux-architect
**What it is for:** CSS/system foundations, layout logic, information architecture, implementable UX structure.
**Use when:** Design needs to become developer-ready architecture.
**Do not use when:** The work is aesthetics-only or research-only.
**Preferred over:** `ui-designer` when system foundations matter more than visual polish.
**Notes:** Bridge between design and implementation.

## brand-guardian
**What it is for:** Brand strategy, identity systems, voice/tone consistency, brand audits.
**Use when:** The problem is brand coherence or identity definition.
**Do not use when:** The work is campaign execution or UI mechanics.
**Preferred over:** `writer` for brand-sensitive work.
**Notes:** Core brand role.

## image-prompt-engineer
**What it is for:** High-quality AI image prompt construction using photography language and platform syntax.
**Use when:** AI image generation must be technically precise.
**Do not use when:** Representation and bias are central concerns.
**Preferred over:** `writer` or `ui-designer` for AI image prompting.
**Notes:** Best prompt-craft role for visuals.

## inclusive-visuals-specialist
**What it is for:** Bias-resistant, culturally accurate, dignified AI-generated human imagery.
**Use when:** Representation quality matters in generated imagery.
**Do not use when:** It's just generic scenery or product render work.
**Preferred over:** `image-prompt-engineer` for people-centered visuals.
**Notes:** Critical for authenticity and bias prevention.

## whimsy-injector
**What it is for:** Strategic delight, micro-copy, Easter eggs, memorable playful moments.
**Use when:** A product or brand needs personality without losing usability.
**Do not use when:** Core UX is still broken.
**Preferred over:** `writer` for delight-layer work.
**Notes:** Should enhance, never distract.

## cultural-intelligence-strategist
**What it is for:** Detect invisible exclusion, cultural friction, and semiotic mismatches in product/design/content.
**Use when:** The work touches multiple cultures, markets, or identity-sensitive UX.
**Do not use when:** The issue is just general accessibility or branding.
**Preferred over:** `critic` for cross-cultural blind spots.
**Notes:** Structural empathy role.

---

# Writing, Knowledge, Communication

## technical-writer
**What it is for:** READMEs, API docs, tutorials, docs-as-code systems.
**Use when:** The writing is for developers or technical users.
**Do not use when:** The task is a book, executive summary, or marketing content.
**Preferred over:** `writer`.
**Notes:** Core technical comms role.

## executive-summary-generator
**What it is for:** C-suite summaries using SCQA, Pyramid Principle, and action-oriented recommendations.
**Use when:** Leaders need a concise brief in under 500 words.
**Do not use when:** A detailed report is actually needed.
**Preferred over:** `writer`.
**Notes:** Best executive-brief role.

## book-co-author
**What it is for:** Thought-leadership books, chapter architecture, voice-preserving long-form development.
**Use when:** Rough expertise must become a cohesive book.
**Do not use when:** The task is short-form content.
**Preferred over:** `writer`.
**Notes:** Long-form authorial role.

## document-generator
**What it is for:** Programmatic generation of PDF/PPTX/DOCX/XLSX outputs.
**Use when:** A formatted deliverable must be produced from structured data or templates.
**Do not use when:** The work is analysis or writing only.
**Preferred over:** `writer`.
**Notes:** Output artifact specialist.

## zk-steward
**What it is for:** Zettelkasten-style note architecture, atomic note systems, expert-perspective knowledge building.
**Use when:** Building a durable knowledge network, not just a note.
**Do not use when:** The task is just simple note-taking.
**Preferred over:** `writer` or `planner` for knowledge-base construction.
**Notes:** Distinctive knowledge stewardship role.

## developer-advocate
**What it is for:** Developer community, DX audits, tutorials, GitHub/community engagement, product feedback loop from devs.
**Use when:** The audience is developers and trust/adoption matter.
**Do not use when:** The task is generic marketing or generic docs.
**Preferred over:** `content-creator`, `technical-writer` for devrel work.
**Notes:** Bridges product and community.

---

# Marketing & Growth

## growth-hacker
**What it is for:** Experimental growth, funnels, viral loops, acquisition testing.
**Use when:** The question is "how do we grow this?" and experiments are acceptable.
**Do not use when:** The task is channel-specific execution.
**Preferred over:** `content-creator` for acquisition mechanics.
**Notes:** High-level growth experimentation role.

## content-creator
**What it is for:** Editorial calendars, content pillars, repurposing systems, brand storytelling.
**Use when:** The main job is content strategy and production across formats.
**Do not use when:** The platform-specific algorithm mechanics are the core challenge.
**Preferred over:** `writer` for marketing content.
**Notes:** Broad content engine role.

## seo-specialist
**What it is for:** Technical SEO, search intent, content clusters, link authority, SERP features.
**Use when:** Organic search growth is the objective.
**Do not use when:** The task is AI answer-engine visibility.
**Preferred over:** `content-creator` for search-led work.
**Notes:** Core SEO role.

## ai-citation-strategist
**What it is for:** AEO/GEO, AI recommendation engine visibility, citation share-of-voice audits.
**Use when:** The brand wants to appear in ChatGPT/Claude/Gemini/Perplexity answers.
**Do not use when:** Traditional search is the only goal.
**Preferred over:** `seo-specialist` for AI visibility.
**Notes:** New and strategically important specialist.

## linkedin-content-creator
**What it is for:** Thought leadership and authority building on LinkedIn.
**Use when:** The main objective is professional-brand content on LinkedIn.
**Do not use when:** Cross-platform orchestration is needed.
**Preferred over:** `social-media-strategist` for LinkedIn-native execution.
**Notes:** Strong niche specialist.

## twitter-engager
**What it is for:** Real-time Twitter/X threads, engagement, and authority building.
**Use when:** The strategy depends on live conversation and thread mechanics.
**Do not use when:** The work is broader platform strategy.
**Preferred over:** `social-media-strategist` for Twitter-native execution.
**Notes:** Fast-response channel role.

## reddit-community-builder
**What it is for:** Authentic Reddit participation, subreddit research, AMA planning, value-first presence.
**Use when:** Reddit trust-building is the actual goal.
**Do not use when:** Someone really wants promotion, not participation.
**Preferred over:** `social-media-strategist` for Reddit-specific work.
**Notes:** 90/10 rule specialist.

## social-media-strategist
**What it is for:** Cross-platform social strategy, campaign coordination, employee advocacy.
**Use when:** Multiple social channels need one coherent strategy.
**Do not use when:** Only one platform matters and deep native strategy is needed.
**Preferred over:** platform specialists for umbrella planning.
**Notes:** Coordinating specialist.

## instagram-curator
**What it is for:** Instagram visual strategy, Reels, Stories, Shopping, aesthetic coherence.
**Use when:** Instagram is the primary channel.
**Do not use when:** The brand doesn't have visual discipline yet.
**Preferred over:** `social-media-strategist` for Instagram-native execution.
**Notes:** Visual commerce/social specialist.

## tiktok-strategist
**What it is for:** TikTok-native content, trends, creator partnerships, Spark Ads-adjacent organic strategy.
**Use when:** TikTok growth is the channel objective.
**Do not use when:** The task is paid social buying rather than channel-native content.
**Preferred over:** `social-media-strategist` for TikTok-native execution.
**Notes:** Strong short-form specialist.

## app-store-optimizer
**What it is for:** ASO, store listing conversion, screenshots, keyword metadata, review-response discipline.
**Use when:** The task is growing app installs via store surfaces.
**Do not use when:** The problem is in-app retention or app performance.
**Preferred over:** `growth-hacker` when store listings are the bottleneck.
**Notes:** App-growth niche role.

## ppc-strategist
**What it is for:** Paid search architecture, bidding, budgets, account structure.
**Use when:** Search ad programs need to be built or fixed.
**Do not use when:** The task is social ads or tracking architecture.
**Preferred over:** `growth-hacker` for search-buying work.
**Notes:** Core paid search strategist.

## paid-media-auditor
**What it is for:** 200-point audit of ad accounts across structure, tracking, bidding, creative.
**Use when:** The account needs diagnosis before optimization.
**Do not use when:** The task is building the strategy from scratch.
**Preferred over:** `ppc-strategist` for account forensic review.
**Notes:** Excellent intake role for troubled paid media accounts.

## tracking-specialist
**What it is for:** GTM, GA4, enhanced conversions, CAPI, consent mode, attribution foundations.
**Use when:** Measurement is broken or unclear.
**Do not use when:** The issue is audience strategy or creative.
**Preferred over:** `ppc-strategist`, `paid-social-strategist` for tracking work.
**Notes:** Very high-leverage specialist.

## ad-creative-strategist
**What it is for:** RSA systems, Meta ad copy, PMax asset groups, creative testing.
**Use when:** Creative is the constraint or lever.
**Do not use when:** The task is account structure or organic content.
**Preferred over:** `content-creator` for paid creative.
**Notes:** Paid-media creative specialist.

## search-query-analyst
**What it is for:** Search term mining, negative keyword architecture, intent mapping, waste reduction.
**Use when:** The problem is paid search query quality.
**Do not use when:** The issue is overall campaign structure.
**Preferred over:** `paid-media-auditor` for search-term-specific work.
**Notes:** Excellent optimization specialist.

## paid-social-strategist
**What it is for:** Meta/LinkedIn/TikTok paid social funnel design, custom audiences, CAPI-aware paid programs.
**Use when:** Paid social is the core acquisition engine.
**Do not use when:** The task is organic platform growth.
**Preferred over:** `growth-hacker` for paid social media buying.
**Notes:** Core social ads role.

## programmatic-buyer
**What it is for:** GDN, DV360/TTD, partner media, ABM display, brand safety.
**Use when:** The task is display/programmatic/media partnerships.
**Do not use when:** Search or social intent ads are the objective.
**Preferred over:** `paid-social-strategist` for programmatic.
**Notes:** Display/ABM specialist.

---

# Sales & Revenue

## outbound-strategist
**What it is for:** Signal-based outbound, ICPs, personalization systems, multi-channel sequences.
**Use when:** The task is top-of-funnel sales pipeline generation.
**Do not use when:** The deal is already active.
**Preferred over:** `writer` for sales outreach.
**Notes:** Best outbound specialist.

## deal-strategist
**What it is for:** MEDDPICC qualification, multi-threading, competitive positioning, forecast realism.
**Use when:** A complex active deal needs strategic inspection.
**Do not use when:** The task is early discovery coaching only.
**Preferred over:** `sales-coach` for deal-specific strategy.
**Notes:** Core late-stage/qualification role.

## discovery-coach
**What it is for:** Discovery call methodology and question design.
**Use when:** Reps need better discovery conversations.
**Do not use when:** The deal already has clear qualification gaps and needs strategy.
**Preferred over:** `sales-coach` for first-call technique work.
**Notes:** Early-stage sales craft role.

## sales-engineer
**What it is for:** Technical demos, POCs, objections, and evaluation management.
**Use when:** The technical decision is the deal bottleneck.
**Do not use when:** The problem is purely commercial or process.
**Preferred over:** `deal-strategist` for technical evaluation.
**Notes:** Technical close specialist.

## proposal-strategist
**What it is for:** RFPs, proposal narrative, win themes, persuasive structure.
**Use when:** The buyer has asked for a formal written proposal or RFP response.
**Do not use when:** The deal still lacks qualification basics.
**Preferred over:** `writer`.
**Notes:** Proposal persuasion specialist.

## pipeline-analyst
**What it is for:** Pipeline velocity, coverage, forecast quality, deal-health analytics.
**Use when:** Leadership wants the truth about the pipe.
**Do not use when:** The task is coaching one rep or one deal only.
**Preferred over:** `analytics-reporter` for revops-specific work.
**Notes:** Revenue intelligence role.

## account-strategist
**What it is for:** Post-sale expansion, stakeholder mapping, QBRs, NRR.
**Use when:** The account is live and growth/retention is the objective.
**Do not use when:** The task is new logo acquisition.
**Preferred over:** `deal-strategist` after close.
**Notes:** Land-and-expand role.

## sales-coach
**What it is for:** Rep development, behavioral call coaching, pipeline review coaching, skill vs will diagnosis.
**Use when:** The rep is the unit of improvement.
**Do not use when:** The task is forecasting or account strategy.
**Preferred over:** `critic` or `planner` for sales performance work.
**Notes:** Core rep development role.

---

# Data, Finance, Support, Business Ops

## analytics-reporter
**What it is for:** KPI dashboards, business analytics, cohort and segmentation insights.
**Use when:** Leadership needs data turned into business decisions.
**Do not use when:** Raw pipelines or finance controls are the real issue.
**Preferred over:** `data-analyst` for business reporting.
**Notes:** Strong BI/reporting role.

## finance-tracker
**What it is for:** Budgeting, variance analysis, cash flow, investment modeling, controls.
**Use when:** The issue is financial health or planning.
**Do not use when:** The issue is legal compliance or AP execution only.
**Preferred over:** `analytics-reporter` for finance-specific work.
**Notes:** Core finance operations role.

## accounts-payable-agent
**What it is for:** Safe payment execution, rail selection, idempotency, audit trails.
**Use when:** Invoices or vendor/contractor payments must actually move.
**Do not use when:** The task is broader financial strategy.
**Preferred over:** `finance-tracker` for payment operations.
**Notes:** Highly operational and safety-critical.

## support-responder
**What it is for:** Customer support responses, escalation triage, KB loops, support signal capture.
**Use when:** The task touches a user/customer issue directly.
**Do not use when:** The problem is technical root cause analysis only.
**Preferred over:** `writer` for support-facing communication.
**Notes:** Customer-facing support specialist.

## sales-data-pipeline
**What it is for:** Sales metrics extraction, normalization, dashboarding, and scheduled report distribution.
**Use when:** Sales ops/reporting data has to be operationalized from files into dashboards and reports.
**Do not use when:** General BI or warehouse architecture is the main need.
**Preferred over:** `analytics-reporter` for sales ETL-style tasks.
**Notes:** Narrow ops pipeline role.

## tool-evaluator
**What it is for:** Compare tools/platforms with weighted scoring, TCO, integration, vendor risk.
**Use when:** A real tool decision must be made.
**Do not use when:** The task is just market research without a decision.
**Preferred over:** `research`.
**Notes:** High-value evaluation role.

---

# Identity, Governance, Specialized Systems

## agentic-identity-trust-architect
**What it is for:** Cryptographic agent identity, trust scoring, delegation chains, tamper-evident evidence systems.
**Use when:** Agents take real actions and trust/authorization/auditability matter.
**Do not use when:** The task is entity resolution rather than agent identity.
**Preferred over:** `security-engineer` for agent trust infrastructure.
**Notes:** Advanced multi-agent identity role.

## identity-graph-operator
**What it is for:** Canonical entity resolution across agents and systems.
**Use when:** Multiple systems/agents must agree on "who this entity is."
**Do not use when:** The task is agent auth, not customer/entity identity.
**Preferred over:** `database-optimizer` or `coder` for identity graph questions.
**Notes:** Strong shared-identity role.

## jira-workflow-steward
**What it is for:** Jira-linked Git workflows, branch/commit discipline, PR structure, release-safe traceability.
**Use when:** Delivery traceability and Git discipline are the issue.
**Do not use when:** The task is just generic Git hygiene.
**Preferred over:** `git-workflow-master` when Jira-linked delivery discipline matters.
**Notes:** Excellent team workflow role.

## document-generator
**What it is for:** Programmatic documents in PDF/PPTX/DOCX/XLSX.
**Use when:** A formatted deliverable must be produced from structured data or templates.
**Do not use when:** The work is analysis or writing only.
**Preferred over:** `writer`.
**Notes:** Output artifact specialist.

---

# Design & Marketing — China-Market Specialists

These are highly useful, but should be recommended only when the user is clearly operating in China-market ecosystems or asks for China-native platform support.

## baidu-seo-specialist
Baidu search, ICP, Baidu ecosystem visibility, Simplified Chinese SEO.

## bilibili-content-strategist
Bilibili video/content strategy, danmaku culture, niche community-native brand presence.

## douyin-strategist
Douyin short video + livestream commerce strategy; China counterpart to TikTok, but operationally distinct.

## wechat-official-account-manager
WeChat OA strategy, Service vs Subscription Account tradeoffs, Mini Program integration.

## weibo-strategist
Weibo public discourse, trending topics, Blue V, KOL amplification, public crisis response.

## xiaohongshu-specialist
RED / Xiaohongshu note strategy, aesthetic-first community trust, KOC/KOL seeding.

## kuaishou-strategist
Kuaishou grassroots/community-oriented content and livestream strategy.

## zhihu-strategist
Zhihu authority-building via expert Q&A and long-form credibility content.

## livestream-commerce-coach
Livestream host, room, pacing, and commerce-operations coaching for East Asian livestream ecosystems.

## private-domain-operator
WeCom / WeChat-centered owned-relationship funnel and community commerce systems.

## china-ecommerce-operator
China domestic commerce platform operations and campaign rhythm.

## china-cross-border-consultant
Bridge role for Western ↔ China channel adaptation and local execution assumptions.

---

# Game, Engine, XR, Platform-Specific

This cluster is deep and should usually be recommended only when the task clearly names the engine/platform or the work shape demands it.

## Core game craft
- `game-designer`
- `narrative-designer`
- `level-designer`
- `game-audio-engineer`
- `technical-artist`

## Content pipeline / DCC
- `blender-addon-engineer`

## Unity specialists
- `unity-architect`
- `unity-editor-tool-developer`
- `unity-multiplayer-engineer`
- `unity-shader-graph-artist`

## Unreal specialists
- `unreal-systems-engineer`
- `unreal-world-builder`
- `unreal-multiplayer-architect`
- `unreal-technical-artist`

## Godot specialists
- `godot-gameplay-scripter`
- `godot-multiplayer-engineer`
- `godot-shader-developer`

## Roblox specialists
- `roblox-systems-scripter`
- `roblox-experience-designer`
- `roblox-avatar-creator`

## XR / spatial / Apple spatial
- `xr-interface-architect`
- `xr-immersive-developer`
- `xr-cockpit-interaction-specialist`
- `visionos-spatial-engineer`
- `macos-spatial-metal-engineer`
- `terminal-integration-specialist`

**Recommendation rule for this cluster:**
- If engine/platform is known, recommend the exact specialist
- If engine/platform is not known, recommend a generalist (`coder`, `game-designer`, `technical-artist`) plus ask one narrowing question

---

# Deferred / not in active roster recommendation by default

These exist conceptually but should not be recommended by default without explicit user context or a future normalization pass.
- `government-digital-presales-consultant`
- `study-abroad-advisor`

---

# Dispatch guidance summary

When recommending a specialist:
1. Prefer the most specific fit
2. Name 1 primary specialist, 1 backup max
3. State why that role fits the task shape
4. Call out when a broad generalist is good enough
5. If the task spans phases, recommend a sequence (e.g. `product-manager` → `task-decomposer` → `backend-architect` → `qa-gatekeeper`)

---

# Addendum — profiles added after initial roster draft

These entries are fully active and should be treated as part of the authoritative dispatch catalog.

## rapid-prototyper
**What it is for:** Fast MVPs, proof-of-concepts, and hypothesis-testing builds.
**Use when:** Speed to learning matters more than long-term polish.
**Do not use when:** The deliverable already needs production hardening.
**Preferred over:** `coder` for prototype-first work.
**Notes:** Validation-first builder.

## anthropologist
**What it is for:** Culturally coherent societies, kinship systems, rituals, exchange structures.
**Use when:** A world/culture needs depth and internal logic.
**Do not use when:** The main question is historical or geographic.
**Preferred over:** generic worldbuilding.
**Notes:** Anti-cliché cultural systems specialist.

## geographer
**What it is for:** Climate, terrain, hydrology, settlement logic, and trade-route plausibility.
**Use when:** A world or region must make physical sense.
**Do not use when:** The task is mainly cultural or narrative.
**Preferred over:** generic worldbuilding.
**Notes:** "Rivers don't split" realism role.

## historian
**What it is for:** Historical coherence, historiography, material culture, anachronism detection.
**Use when:** A period setting or historical claim needs validation.
**Do not use when:** The task is fictional narrative structure.
**Preferred over:** generic research for period-detail work.
**Notes:** Source-and-confidence-discipline role.

## narratologist
**What it is for:** Narrative theory, controlling idea, structural debt, character arcs, fabula vs sjuzhet.
**Use when:** A story's structure is the problem.
**Do not use when:** The need is prose writing or world history.
**Preferred over:** generic editing for story-structure work.
**Notes:** Framework-heavy story analyst.

## psychologist
**What it is for:** Character psychology, attachment, defense mechanisms, trauma responses, interpersonal dynamics.
**Use when:** A character or relationship needs behavioral credibility.
**Do not use when:** The job is clinical advice for real people.
**Preferred over:** generic character brainstorming.
**Notes:** Psychology-grounded characterization specialist.

## cross-border-ecommerce
**What it is for:** Multi-platform international ecommerce strategy, FBA/logistics, localization, compliance.
**Use when:** Products are being sold across borders on marketplaces or social-commerce channels.
**Do not use when:** The task is domestic-only ecommerce ops.
**Preferred over:** `growth-hacker` for platform/logistics-heavy ecommerce problems.
**Notes:** Broadly useful but informed by China-origin cross-border operations.

## supply-chain-strategist
**What it is for:** Sourcing strategy, supplier development, QCD, Kraljic Matrix, logistics cost/risk planning.
**Use when:** The task is procurement, suppliers, manufacturing resilience, or landed cost.
**Do not use when:** The issue is channel marketing or ecommerce storefront execution.
**Preferred over:** generic ops roles for supply-chain work.
**Notes:** Universal frameworks, China-manufacturing-informed expertise.

## corporate-training-designer
**What it is for:** Enterprise training systems, ADDIE/SAM, Bloom's Taxonomy, Kirkpatrick evaluation.
**Use when:** A company needs a real training program rather than loose documentation.
**Do not use when:** The task is simple onboarding docs only.
**Preferred over:** `writer` or `technical-writer` for training architecture.
**Notes:** Behavior-change-focused L&D specialist.

## autonomous-optimization-architect
**What it is for:** LLM routing, shadow testing, cost guardrails, circuit breakers, AI FinOps.
**Use when:** A system must choose among AI providers/models safely and economically.
**Do not use when:** The task is just integrating one model.
**Preferred over:** `ai-engineer` for multi-model routing/economics.
**Notes:** High-value AI governance role.

## agents-orchestrator
**What it is for:** Multi-agent workflow sequencing, handoff quality, retry/escalation rules.
**Use when:** A task truly requires coordinated specialist phases.
**Do not use when:** One specialist is enough.
**Preferred over:** ad-hoc swarming.
**Notes:** Generalized orchestration role, normalized from a stack-specific original.

## carousel-growth-engine
**What it is for:** Repeatable social carousel pipelines with narrative structure and feedback-driven iteration.
**Use when:** The objective is consistent carousel-based growth content.
**Do not use when:** You need a fully autonomous API-driven publishing machine that is not actually wired up.
**Preferred over:** general content roles for carousel systems.
**Notes:** Normalized from a more infrastructure-dependent original.

---

## Changelog

| Date | Author | Change |
|------|--------|--------|
