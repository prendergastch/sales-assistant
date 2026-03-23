# Moderne — ICP, Territory & Account Research Context
*Reference file for selling Moderne.ai | Last updated: March 20, 2026*

---

## 1. IDEAL CUSTOMER PROFILE (ICP)

### The Core Fit Signal
Moderne's sweet spot is any enterprise engineering organization with a **large, aging Java codebase** that is experiencing the compounding cost of technical debt — and does not have a systematic, automated way to address it.

### Firmographic Profile

| Dimension | Ideal Fit |
|---|---|
| **Industry** | Financial Services (banking, capital markets, insurance), InsurTech, FinTech, Software/SaaS, HealthTech |
| **Size** | 50+ contributing developers minimum (maps to CD pricing model); hundreds to thousands of repositories |
| **Codebase age** | Established enough to have accumulated meaningful technical debt — typically 5+ years of active development |
| **Primary language** | Java-heavy is highest priority; multi-language (Java + JS + Python) expands value prop |
| **Geography** | North America primary |

### Industry Fit Scoring (High → Low)

1. **Financial Services / Banking** — Regulatory pressure, large legacy Java codebases, security mandates, compliance-driven remediation requirements, high CD count potential. Reference customers: Capital One, Morgan Stanley, JP Morgan Chase, Bank of America, American Express, Desjardins.
2. **Insurance** — Same regulatory and security drivers as banking. Reference customers: Allstate, Liberty Mutual, Shelter Insurance.
3. **InsurTech / FinTech** — Strong tech debt + compliance needs, often Java-first.
4. **Software / SaaS** — Engineering velocity, developer productivity, large repo counts. Reference customers: Project44, Squarespace, Airbnb.
5. **HealthTech / Healthcare** — Regulatory pressure (HIPAA), growing Java footprint.
6. **Transportation / Logistics** — Large Java estates, operational reliability requirements.
7. **Retail / eCommerce** — Lower priority unless engineering-heavy with substantial Java.
8. **Hospitality / Consumer** — Generally lowest fit; limited Java density or developer productivity mandate.

### Behavioral & Situational Fit Signals

**Strong fit indicators:**
- Confirmed OpenRewrite usage in the org (GitHub, Maven, Gradle configs, engineering blog posts, job postings)
- Active AI coding assistant rollout (GitHub Copilot Enterprise, Cursor, Claude Code) → Prethink/agent tools entry point
- Known Java version debt (running Java 8 or 11 with pressure to upgrade)
- CVE remediation backlog or recent security incident
- Active framework migration (Spring Boot 2 → 3, Spring Framework 5 → 6, etc.)
- Post-M&A codebase consolidation underway
- Cloud migration program announced
- New engineering leadership hire (VP/CTO) with modernization mandate
- Platform team or Developer Productivity team exists as a function

**Disqualifying signals:**
- Primarily .NET or COBOL shop (until C# support launches)
- Very small engineering org (<20 developers)
- No central platform team or equivalent function
- Recently completed a major Java migration manually (short-term demand satisfied)

### Java Score — Proxy for Developer Density
**Definition:** A LinkedIn employee search hit count for Java-related roles at a company. Used as a proxy for Java developer density and codebase scale.

**How to use it:**
- Search LinkedIn for employees of a company with Java-related keywords
- Count the results
- Normalize against a max of ~5,500 (General Motors) using a log scale for fair comparison across company sizes
- Higher Java Score = more Java developers = larger potential codebase surface area = larger potential deal

**Important nuance:** A high Java Score at a non-ICP company (e.g., hospitality) is less valuable than a moderate Java Score at a financial services company. Industry fit acts as a multiplier.

---

## 2. BUYER PERSONAS

### The Three Stakeholders to Map in Every Deal

**1. Economic Buyer — Approves the Budget**
- VP Engineering, SVP Engineering, CTO, CTOO, Chief Innovation Officer, Group VP Engineering
- Cares about: Strategic ROI, org-wide impact, risk reduction, engineering velocity at scale
- Messaging angle: Business outcomes, investment language, competitive advantage, cost of the status quo
- Won't sign without: A credible champion, a business case, a compelling event

**2. Champion — Drives the Deal Internally**
- Director of Engineering, Sr. Director Engineering, Platform Engineering Director, Engineering Chapter Lead, Head of Developer Productivity, Head of Platform Engineering
- Cares about: Making their team move faster, solving a specific problem they own, internal credibility from delivering a win
- Messaging angle: Operational outcomes, time savings, how this makes their team look
- Won't champion without: Believing in the solution AND trusting the sales relationship

**3. Technical Evaluator — Validates Feasibility**
- Principal Engineer, Staff Engineer, Distinguished Engineer, Technical Fellow, Lead Engineer, Senior Principal Engineer
- Cares about: Technical accuracy, determinism, integration with existing workflows, not breaking things
- Messaging angle: Technical honesty, peer-to-peer, specific to the actual code problem
- Can kill a deal: If they don't believe in the technical approach, they will say so internally

### The Champion Matters Most
Platform teams, central dev teams, and engineering chapter leads are Moderne's natural buyers. They are responsible for managing tooling and standards across the engineering organization — which is exactly the use case Moderne serves. Finding and developing a champion in this function is the single most important activity in any Moderne deal.

---

## 3. EXISTING CUSTOMER REFERENCES (BY VERTICAL)

| Vertical | Reference Customers |
|---|---|
| Financial Services / Banking | Capital One, Morgan Stanley, JP Morgan Chase, Bank of America, American Express, Desjardins |
| Insurance | Allstate, Liberty Mutual, Shelter Insurance |
| Software / Tech | Project44, Squarespace, Airbnb |
| Agent Tools Pivot | Morgan Stanley (primary Prethink/agent tools reference) |

*Note: Case studies for the Agent Tools / Prethink pivot are still being developed as of early 2026. Morgan Stanley is the primary reference but may not be available for all prospect conversations. Use judiciously.*

---

## 4. TERRITORY STRUCTURE

### Account List
Chris's territory consists of ~92 prioritized accounts in Salesforce. The master territory spreadsheet is the working document for tracking all research, contacts, and outreach activity.

**File:** `Moderne_Territory_Prioritization_2026_[version].xlsx`

### Account Tiering System

Accounts are scored on a **75-point scale** across four dimensions:

| Dimension | Max Points | Description |
|---|---|---|
| **Java Score (Normalized)** | 40 | Log-normalized LinkedIn Java developer density. Normalized against a max of 5,500. |
| **Industry Fit** | 10 | FinServ/Insurance = 10, InsurTech/FinTech = 9, Software = 8, HealthTech = 7, Healthcare/eComm = 6, Other = 3–5 |
| **Account Status** | 25 | Active Deal = 25, Stuck/Procurement = 20, Dead/Lost Deal = 18, Warm = 12, Churned = 5, Cold = 0 |
| **OpenRewrite User** | 10 | Confirmed organic community usage — strong inbound pull signal |

**Tier Definitions:**

| Tier | Threshold | Account Count | Action |
|---|---|---|---|
| **Tier 1** | Score ≥39 OR active/lost/dead/stuck deal status | ~26 accounts | Deep research + immediate outreach |
| **Tier 2** | Score 28–43 | ~58 accounts | Sequenced outreach within 60 days |
| **Tier 3** | Score <28 | ~8 accounts | Monitor for trigger events |

**Important note on dead/lost deals:** These are always Tier 1 regardless of score. A lost deal due to procurement friction or organizational change is not a product loss — it is a re-engagement opportunity with a pre-warmed account.

### Prethink Cadence Column
A prospecting activity tracker (✓ / —) in the territory spreadsheet. Marks whether a Prethink-focused outreach cadence has been run into the account. This is **not** a scoring factor — it is purely an activity tracker so Chris can see which accounts have already received agent tools outreach.

---

## 5. ACCOUNT RESEARCH OUTPUT FORMAT

All account research is captured in the territory spreadsheet across three tabs:

### Tab 1: Territory Prioritization
Master account list with scoring, tiering, and working notes.

**Key columns:**
- Rank, Tier, Company, Industry
- Java Score (Raw + Normalized)
- Industry Fit, Account Status, Status Score
- OpenRewrite User (Yes/No)
- Total Score (/75)
- Prethink Cadence Run (✓ / —)
- Salesforce Notes (existing CRM context)
- Research Notes (key initiatives / hooks found in research)
- Champion / Key Contact
- Next Action

### Tab 2: Account Intelligence
One row per discrete intelligence finding per account.

| Column | Description |
|---|---|
| **Account** | Company name |
| **Category** | Type of signal (e.g., "Platform Modernization", "AI / Developer Productivity", "Microsoft Partnership", "Key Contact", "Prior Deal Context") |
| **Intelligence** | The specific finding in plain language |
| **Source / URL** | Clickable link to original source. Internal CRM notes labeled as "Internal CRM Notes." |
| **Relevance to Moderne** | One-line explanation of why this finding matters for the sale |

### Tab 3: Prospect Identification
One row per prospect per account.

| Column | Description |
|---|---|
| **Account** | Company name |
| **Name** | Full name (★ prefix if warm connection confirmed) |
| **Title** | Current title |
| **Role Level** | VP / Director / Principal |
| **LinkedIn / Source** | Clickable LinkedIn URL |
| **Notes & Relevance** | Why this person matters for Moderne specifically |
| **Subject Line** | Drafted outbound email subject line |
| **Draft Email** | Full personalized email body (50–100 words, from chris@moderne.io) |

---

## 6. ACCOUNTS WITH DOCUMENTED CONTEXT (BATCH 1)

The following accounts have been fully researched and documented in the territory spreadsheet as of March 2026.

### ACI Worldwide (Tier 1 — Active Deal)
- **Key signal:** Launching ACI Connetic — cloud-native Java replatforming of a 50-year-old payments platform. New CITO JP Krishnamoorthy hired January 2026 with explicit AI + modernization mandate. Microsoft Azure confirmed cloud platform.
- **Primary champion:** Naveen Bajjuri — Head of Cloud Native Dev (warm connection)
- **Next action:** Active deal — advance use cases and find budget path. Leverage Naveen Bajjuri connection.
- **Source:** https://investor.aciworldwide.com/news-releases/news-release-details/aci-worldwide-appoints-jp-krishnamoorthy-lead-technology

### Indeed (Tier 1 — Warm)
- **Key signal:** Technical Fellow Michael Werle published "Become Builders, Not Coders" (March 2026) — publicly writing about agentic coding tools, identifies as "mostly a Java guy." Platform team AI-forward strategy confirmed.
- **Objection on file:** Prior meeting expressed hesitancy that determinism can handle edge cases → answer with LST accuracy story
- **Primary champion:** Michael Werle — Technical Fellow, Core Infrastructure & Platform Engineering
- **Next action:** Re-engage using Werle's blog post as hook. Address determinism objection directly.
- **Source:** https://engineering.indeedblog.com/blog/2026/03/become-builders-not-coders/

### The Travelers Companies (Tier 1 — Lost Deal Re-engage)
- **Key signal:** $1.5B+ IT spend in 2024, nearly half to strategic initiatives. CTOO Mojgan Lefebvre publicly named technical debt reduction as a top priority. AVP Kendra Werkheiser owns Engineering Portal and tech debt mandate. 7,000 technologists.
- **Prior deal:** Lost when introduced to Enterprise Architecture — no clear ownership. Prior champion: AVP Joe Iannello.
- **Re-engage path:** Target Enterprise Architecture and Engineering Chapter team. Platform-wide framing, not single-team pitch.
- **Primary champion:** Jason Wilczak — AVP Software Engineering, Enterprise Engineering Chapter Lead (1st degree warm connection)
- **Source:** https://www.ciodive.com/news/travelers-insurance-cloud-ai-modernization-investments/738171/

### Ameriprise Financial (Tier 1 — Lost Deal Re-engage)
- **Key signal:** VP of AI & Application Development (Girish Bangalore) confirmed. AI investment confirmed publicly. "One of the leading technology platforms in the industry."
- **Prior deal:** Lost due to MSA/procurement friction — not a product loss. Previous contacts: Jamie Hauser & Chris Senanyake.
- **⚠️ Flag:** Benjamin Hauser (VP Architecture & Software Engineering) — verify relationship to prior deal contact Jamie Hauser before outreach.
- **Re-engage path:** Lead with Girish Bangalore via agent tools angle. Resolve MSA structure before re-entering procurement.
- **Source:** https://www.financial-planning.com/list/ibd-elite-2025-how-independent-wealth-firms-use-ai

### Duolingo (Tier 1 — Dead Deal Re-engage)
- **Key signal:** 100+ microservices, active tech debt culture documented in FinOps blog (Dec 2025), codebase rewrite culture confirmed.
- **Prior deal:** OpenRewrite + AI golden path migration — dead. **DO NOT repeat OpenRewrite framing.**
- **Re-engage path:** Lead with Prethink/agent tools as a fresh angle. Warm intro via Dan Cozzi or Andrew Greene → Fabio Lessa (VP Engineering).
- **Source:** https://blog.duolingo.com/finops/

---

## 7. KEY TRIGGER EVENTS TO MONITOR

| Signal | Why It Matters for Moderne |
|---|---|
| New CTO / VP Engineering / Head of Platform hired | Fresh mandate, new budget cycle, open to new tooling |
| Java version EOL announcements (Java 8, 11, etc.) | Immediate migration trigger — known pain, known timeline |
| Major CVE / security incident (Log4Shell-type) | Security remediation urgency — creates executive buy-in |
| Cloud migration program announced | Cloud readiness use case — code modernization required |
| M&A activity | Codebase consolidation — Moderne's migration engineering use case |
| Engineering blog post mentioning AI agents, tech debt, or OpenRewrite | Warm, specific outreach hook — they're already thinking about this |
| Microsoft Azure partnership or GitHub Enterprise rollout | Copilot ecosystem → Prethink/agent tools conversation |
| Earnings call mentioning "modernization," "technical debt," "developer productivity" | Executive alignment signal — leadership is bought in |
| Job postings for "Platform Engineering," "Developer Productivity," "Java Architect," "Migration Engineer" | Active investment signal — budget being deployed |
| New funding round (software companies) | Budget expansion signal |
| Conference talk by an engineer about Java/platform/OpenRewrite | Warm outreach hook + technical credibility signal |

---

## 8. MESSAGING HOOKS BY USE CASE

### Java Modernization Entry Point
*"Your team is being asked to ship new features while simultaneously managing a growing backlog of Java framework upgrades. That math doesn't work — manual remediation will never keep pace with development velocity."*

### Security / CVE Entry Point
*"Traditional scanners create alert backlogs your developers have to manually remediate. One Moderne customer estimated it would take 4 years of developer hours to fix their top 10 CVEs across a few hundred million lines of code. Moderne automated it."*

### Agent Tools / Prethink Entry Point
*"You're investing in AI coding agents to improve developer velocity — but agents operating without structured codebase context re-derive understanding on every run, burning massive token budgets for inconsistent results. Moderne pre-computes that context so your agents start smart."*

### OpenRewrite User Entry Point
*"You're already doing this manually with OpenRewrite on individual repos — which means your team understands the value of automated code transformation better than most. Moderne is how you do it across your entire codebase, with governance and agent tooling built in."*

### Platform Team Entry Point
*"Platform teams are responsible for code standards and tooling across the entire engineering org — but enforcing those standards manually at scale is impossible. Moderne gives platform teams automated, deterministic control over framework versions, dependency health, and code quality across every repo they manage."*

---

*This document covers Moderne's ICP, territory framework, and account context. For product and technology detail, see: `Moderne_Product_Context.md`. For Chris's selling methodology, see: `Chris_Prendergast_AE_Playbook.md`*
