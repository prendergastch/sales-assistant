# Moderne — Product & Technology Context
*Reference file for selling Moderne.ai | Last updated: March 20, 2026*

---

## 1. COMPANY OVERVIEW

**Company:** Moderne, Inc.
**Website:** https://www.moderne.ai
**HQ:** Newton, MA
**Type:** Private
**Tagline:** The Agent Tools Company

**Founding story:** Moderne was founded by Jonathan Schneider (CEO) and Olga Kundzich (CTO). Jonathan created OpenRewrite at Netflix while working on the Engineering Tools team, where he needed to automate code changes across a large codebase governed by a "freedom and responsibility" culture — meaning central teams couldn't force changes on product engineers. OpenRewrite was the solution. Moderne was built to take that open-source capability and scale it across enterprises.

**Leadership:**
- **Jonathan Schneider** — Co-founder & CEO. Creator of OpenRewrite. Java Champion. Founded Micrometer project as a member of the Spring Team. Author of *SRE with Java Microservices* (O'Reilly).
- **Olga Kundzich** — Co-founder & CTO. Previously technical product manager at Pivotal (Spinnaker) and lead software engineer at Dell EMC.

---

## 2. THE CORE TECHNOLOGY

### OpenRewrite
OpenRewrite is an **open-source** automated code refactoring and analysis engine, Apache-licensed and maintained by the community. It was created at Netflix and is now the foundation of Moderne's commercial platform.

- Operates on individual repositories, one at a time
- Uses composable "recipes" — rules-based operations for semantic code search and transformation
- 2,600+ open source recipes in the catalog
- Integrated with build tooling (Maven, Gradle) and CI/CD pipelines
- Free for individual and community use

### Lossless Semantic Tree (LST)
The LST is the foundational data structure that makes OpenRewrite — and Moderne — uniquely powerful. It is a compiler-accurate semantic model of source code.

**What makes it different from a standard AST:**
- **Type-attributed** — knows exactly what every method, class, and variable *is*, not just what it looks like textually. This enables 100% accurate changes with zero false positives.
- **Format-preserving** — captures whitespace, comments, and style markers so that transformations print back with the same coding style as the surrounding code. No PR noise from reformatting.
- **Serializable** — LSTs can be pre-built, cached, and shared across teams. Moderne pre-builds LSTs across an organization's entire codebase so they don't have to be recomputed from scratch on every run.

### Recipes
A recipe is a single unit of code search or transformation. Recipes are composable — simple building blocks can be combined into complex multi-step transformations.

Examples of building block recipes:
- Find Method
- Change Method
- Find Transitive Dependency
- Upgrade Dependency

Examples of composite recipes:
- Spring Boot 2 → 3 migration
- Java 8 → 17 upgrade
- Log4Shell CVE remediation
- javax → jakarta namespace migration

Moderne maintains a set of proprietary recipes for multi-repo analysis, security, and transformation that are commercially available on top of the open-source catalog.

---

## 3. THE MODERNE PLATFORM

Moderne is **not** built directly on top of OpenRewrite. It uses proprietary technology to apply OpenRewrite recipes at enterprise scale — what takes hours or days with OpenRewrite alone takes minutes with Moderne.

### How It Works
1. **Ingest:** Moderne batch-builds and serializes LSTs across an organization's entire codebase — 10 repos or 10,000 repos
2. **Store:** LSTs are cached on disk and shared across teams — built once, reused continuously
3. **Run:** Recipes operate on pre-built LSTs in real time — no recompilation from scratch
4. **Coordinate:** Results (diffs, PRs, data tables) are surfaced through the platform's governance and change management layer

### Key Outcomes
- What takes 4 years of developer hours manually (e.g., remediating top 10 CVEs across hundreds of millions of lines of code) takes minutes with Moderne
- Organizations that go from 40 to 1,200 repositories in 8 years can still manage code health centrally
- A financial services company with 20,000 Spring Boot applications can manage framework migrations as a coordinated campaign rather than individual team efforts

---

## 4. THE AGENT TOOLS PIVOT (2025–2026)

Moderne rebranded as **"The Agent Tools Company"** in 2025, layering a set of tools on top of the platform specifically designed to make AI coding agents faster, cheaper, and more accurate.

### The Core Problem Moderne Solves for Agents
Coding agents (Claude, GitHub Copilot, Cursor, etc.) operating on enterprise codebases repeatedly re-derive understanding of the codebase on every run — reading raw files, reconstructing context, burning tokens. This is slow, expensive, and produces variable results at scale.

Moderne provides the persistent code intelligence, fast search, and deterministic execution infrastructure that agents need to work reliably at enterprise scale.

### The Four Agent Tool Capabilities

| Capability | Tool | What It Does |
|---|---|---|
| **Context** | **Prethink** | Pre-computes structured codebase knowledge (architecture, dependencies, patterns) from LST data. Agents start with accurate context instead of reconstructing it — reducing token consumption and improving accuracy. Built with three of the largest global financial services organizations. Morgan Stanley is the primary public reference. |
| **Search** | **Trigrep** | High-speed semantic code discovery across thousands of repos in sub-second time. Agents and humans identify exactly where work needs to happen without scanning everything. |
| **Recipes** | **Recipe Authorship / OpenRewrite Catalog** | Deterministic transformation primitives — from low-level operations (ChangeMethodName, FindTypes) to high-level migrations (Spring Boot upgrade, Java 17). Agents can select and combine recipes for reliable, repeatable execution rather than generating unpredictable code edits. |
| **Change** | **Changelog / DevCenter** | Portfolio-wide change management — centralized visibility into what's in flight, what's merged, what requires action. Agents and humans operate with shared context to minimize duplication, conflicts, and wasted effort. |

### Key Platform Aspects
- **Faster reasoning** — agents start with structured data, not raw files
- **Higher accuracy** — LST-based deterministic changes vs. probabilistic AI generation
- **Reduced token use** — GPU inference shifted to CPU-based analysis where possible
- **Enterprise-scale** — portfolio-wide visibility and governed execution

### Token Economics Example (Jonathan Schneider, March 2026)
Running Claude Code on a Java 25 upgrade of a single repository:
- **With Moderne recipe tools connected:** ~30,000 tokens, under 3 minutes
- **Without Moderne recipe tools:** ~65 million tokens, 45 minutes — and only 1/3 of the migration completed

---

## 5. ENTERPRISE APPLICATIONS (USE CASES)

### The Four Pillars — Entry Points for Every Deal

**1. Migration Engineering**
Automate major framework migrations across codebases and consolidate the tech stack. Examples:
- Java 8 → 11 → 17 → 21 → 25 upgrades
- Spring Boot 2 → 3 migration
- javax → jakarta namespace migration
- Grails, Quarkus, Micronaut upgrades
- Post-M&A tech stack consolidation

*Key stat:* One Moderne customer estimated 4 years of developer hours to remediate their top 10 CVEs across hundreds of millions of lines of code manually. Moderne automated it.

**2. Security Remediation**
- Identify and upgrade vulnerable direct and transitive dependencies
- Fix OWASP Top 10 vulnerabilities
- Find secrets in code
- Post Quantum Cryptography (PQC) anti-patterns
- Regulatory compliance-driven patching (SOX, DORA, PCI DSS)

*Key stat:* Scanners find vulnerabilities. Moderne fixes them — automated source code changes, not alerts.

**3. Cloud Migration**
Modernize applications for cloud providers from on-premises. Examples:
- Cloud-native tech consolidation (e.g., Datadog → Azure monitoring)
- API modernization for cloud compatibility
- Removing deprecated APIs that block cloud deployment

**4. AI Usage Governance**
Inventory AI models, libraries, and agents across a software portfolio. Monitor usage patterns to support compliance, cost control, and enforcement of approved AI standards. This is an emerging use case as enterprises scale their AI investments.

---

## 6. PORTFOLIO COORDINATION

**Changelog:** Centralized control panel for software changes across teams and organizations. Multi-repo visibility on workflows for agents and humans. Approval actions and audit trail.

**DevCenter:** Progress tracking (and history) for migrations, upgrades, security profiles, and change campaigns. Helps humans and agents execute aligned, governed portfolio updates. Can be reported on at the engineering team, business unit, or corporate level.

---

## 7. DEPLOYMENT OPTIONS

| Edition | Description | Ideal For |
|---|---|---|
| **SaaS Platform (Standard / Enterprise)** | Cloud-hosted. Moderne manages the tenant. Scales horizontally across repos. | Most enterprise customers |
| **DX Edition (Air-Gapped)** | Fully on-premises. Central Service integrates with local Moderne CLI instances. No data leaves the environment. | US Federal Government, highly regulated financial services, defense, national security |

---

## 8. PRICING MODEL

**Two cost components:**

1. **Platform Fee** — The cost to maintain the Moderne tenant/instance for the customer. Fixed component.

2. **Contributing Developer (CD) Fee** — A rolling 90-day window that counts the number of developers who have contributed to repositories under Moderne management. If an organization has 10 repos and 5 developers have committed to those repos in the last 90 days, the CD count is 5.

*Why this matters for positioning:* The CD model scales with active developer activity, not total headcount. A large company with a small central platform team actively managing Moderne may have a lower CD count than expected. This is worth clarifying early in commercial conversations.

---

## 9. LANGUAGE SUPPORT

| Language | Status | Notes |
|---|---|---|
| **Java** | Full support | Deepest recipe catalog. Primary target language. 2,600+ recipes. Primary ICP focus. |
| **JavaScript** | Supported | Growing recipe catalog |
| **Python** | Launched 2025/2026 | Uses LSTs for semantic precision. Enables polyglot campaigns. |
| **C#** | Coming soon | Expands addressable market to .NET shops |

**Note:** Java is where Moderne offers the deepest out-of-the-box value. For multi-language shops, Moderne enables polyglot campaigns that span backend Java services, frontend JavaScript, and Python code simultaneously.

---

## 10. COMPETITIVE POSITIONING

### How Moderne Is Different

**The fundamental distinction:** Scanners find problems. Manual remediation fixes them slowly. AI coding assistants generate code probabilistically. Moderne **automates deterministic fixes at scale** — using compiler-accurate semantic understanding, not pattern matching or token prediction.

| Competitor | How to Position |
|---|---|
| **GitHub Copilot / Cursor / Claude Code / AI coding assistants** | These are coding agents. Moderne is the infrastructure that makes them enterprise-ready. Prethink gives agents structured context. Trigrep gives them accurate repo targeting. Recipes give them deterministic execution. Moderne makes AI investment more efficient — not redundant. "We make your agents faster and cheaper to run." |
| **Snyk / Veracode / AppSec scanners** | They scan and alert. Moderne automates the actual fix — source code changes across your entire codebase simultaneously. Action, not alerts. |
| **Sourcegraph** | Code search and intelligence. Moderne goes further — semantic search via Trigrep, plus deterministic automated fixes at scale. Don't just find the problem; fix it across every repo. |
| **OpenRewrite (self-managed)** | OpenRewrite runs one repo at a time and recomputes from scratch on every run. Moderne pre-builds and caches LSTs, scales across thousands of repos, adds governance, change management, and agent tooling. It's the enterprise platform built on top of OpenRewrite. |
| **Manual remediation / internal scripts** | Manual doesn't scale. Scripts break at the semantic level (they're text-based, not type-aware). One customer: 4 years of developer hours to fix top 10 CVEs manually. Moderne automated it. |
| **"We'll build it ourselves"** | Acknowledge capability. Reframe on time-to-value and opportunity cost. Ask what gets deprioritized while they build it. |

### The Determinism Advantage
This is Moderne's most important technical differentiator and the most common objection from AI-forward teams.

**Objection:** "Can determinism handle our edge cases?"

**Answer:** Moderne's LST is type-attributed — it knows exactly what every piece of code *is*, not just what it looks like as text. This is categorically different from probabilistic AI generation. A recipe targeting `com.google.common.collect.*` will never match a different method that happens to have the same name. There are no false positives. This is why enterprises with strict compliance requirements and thousands of repos trust Moderne with automated changes at scale.

---

## 11. KEY PROOF POINTS & STATS

| Claim | Context |
|---|---|
| **4 years → automated** | One Moderne customer estimated 4 years of developer hours to remediate top 10 CVEs across hundreds of millions of lines of code manually |
| **30K tokens vs. 65M tokens** | Moderne recipe tools reduced Claude Code's token usage by >99% on a Java 25 upgrade task (Jonathan Schneider, March 2026) |
| **20,000 Spring Boot apps** | One financial services customer Moderne has worked with — scale of Java modernization challenge |
| **500M lines of code** | One financial organization's proprietary source code — "from Miami to Montreal" stacked in books if printed |
| **1,200 repos in 8 years** | One Moderne customer's growth from 40 repos — illustrating how codebase scale compounds |
| **Morgan Stanley** | Primary public reference for the Agent Tools / Prethink pivot |
| **55% faster with Copilot** | GitHub Copilot's own reported developer task completion improvement — context for why AI coding tools matter, and why Moderne's infrastructure layer amplifies them |

---

## 12. OPENREWRITE COMMUNITY SIGNAL

When a prospect's engineering org has confirmed OpenRewrite usage, this is a **high-priority warm signal**:
- They already understand the value of automated code transformation
- They're likely doing it manually and at small scale
- The conversation becomes: *"You're already doing this — Moderne is how you do it across your entire codebase, at enterprise scale, with governance"*

**How to detect OpenRewrite usage:**
- GitHub repository configs (pom.xml, build.gradle) referencing OpenRewrite
- Engineering blog posts or conference talks mentioning OpenRewrite
- Job postings referencing OpenRewrite as a skill
- LinkedIn employee profiles mentioning OpenRewrite
- Maven Central download data

---

## 13. THE USE CASE TRAP — IMPORTANT SELLING NOTE

**The single biggest risk in early conversations is getting anchored to one use case.**

It is common for prospects to come in with a specific problem (e.g., "we need to migrate to Java 17"). The natural instinct is to solve that problem and close a deal. But this leads to:
- Smaller deal size
- Less strategic positioning
- More vulnerability to procurement friction
- Harder to expand later

**The right approach:** Use the presenting use case as an entry point, then expand early in discovery:
- "What other modernization work is on your roadmap?"
- "How are you thinking about security remediation at scale?"
- "What's your broader strategy for managing technical debt across your repositories?"

Position Moderne as the **continuous tech debt automation platform** — with migration engineering, security remediation, code quality, cloud readiness, and AI governance as ongoing capabilities, not one-time projects.

---

*This document covers Moderne's product, technology, and competitive positioning. For ICP, territory, and account research, see the companion file: `Moderne_ICP_and_Territory_Context.md`*
