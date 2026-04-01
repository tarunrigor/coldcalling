# PDGMS: Organizational Context Layer for AI
## TechnoFinancial Single Source of Truth
### DeepThought | March 2026

---

# SECTION A: THE PRODUCT

## A1. The One-Sentence Description

PDGMS is a SaaS platform that structures an organization's daily operations on a 5×5 grid (5 vertical authority layers × 5 horizontal value chain functions), producing four atomic data types (Commitments, Specs, Tickets, Reflections) that give AI models structured organizational context instead of unstructured documents.

## A2. Why This Exists — The Specific Problem

**Scenario without PDGMS:** Kreative Organics, a ₹100Cr Indian manufacturer, installs an AI copilot. An executive asks: "Why did we miss the Q3 delivery target?" The copilot searches Slack messages, meeting notes, and email threads. It returns a summary: "Based on discussions, the team faced supply chain challenges and resource constraints." This is useless. The executive already knew that.

**Scenario with PDGMS:** The same question goes to the AI Shell. It executes a database query: `get_constraint_heatmap(program_id='prg_alpha', sprint_id='spr_003')`. The system returns:

```
Constraint Distribution — Program Alpha, Sprint 3:
  Internal Support: 43% (7 tickets, avg resolution: 18 days)
    → 5 tickets routed to Engineering Support Program
    → 2 tickets routed to Procurement Support Program
  Talent: 29% (5 tickets, avg resolution: 11 days)
  Budget: 17% (3 tickets, avg resolution: 6 days)
  Assumptions: 11% (2 tickets)

Root Cause Chain:
  Revenue Program Alpha raised Internal Support ticket IST-031
  → Routed to Engineering Support Program as Order ORD-018
  → Engineering raised Budget constraint ticket BCT-009
  → Routed to Finance at V4
  → Resolution: 14 days (headcount approval)
  → Cascade delay: 22 days total from initial block to resolution
```

The AI copilot then narrates: "The Q3 delivery target was missed because Engineering Support couldn't fulfill dependency requests from Program Alpha. The bottleneck was a Budget constraint — headcount approval took 14 days at V4, cascading into a 22-day total delay. This is a structural pattern: Engineering Support has been the destination for 43% of all constraint tickets in Program Alpha across the last 3 sprints."

Every data point in this response is a timestamp from a state transition, a classification made by an employee at the point of friction, and a routing decision made by the system. Nothing was reconstructed from memory. Nothing was estimated. Nothing was summarized from meeting notes.

**This is the product difference.** PDGMS does not analyze documents. It structures the work itself so that analysis is a database query.

## A3. The 5×5 Grid — Exact Structure

**5 Verticals (who has authority):**

| Layer | Role | Commitment Artifact | Cadence |
|---|---|---|---|
| V5 | Board / Goals | Goal Mandate: "Achieve ₹4Cr ARR by March 2027" | Annual |
| V4 | Strategy | Strategy Brief: "Acquire 15 clients, avg ACV ₹25L" | Quarterly |
| V3 | Programs (TPM) | MicroMap: execution plan with deviation triggers and QA specs | Monthly (sprint boundary) |
| V2 | Management (Supervisor) | Work Assignment: specific tasks for specific people | Weekly |
| V1 | Execution (Employee) | Daily Plan Item: "Today I will do X" | Daily |

**5 Horizontals (what value is being created):**

| Function | What It Does | Example Spec Handoff |
|---|---|---|
| H1 Offers | Senses market need, decides what to offer | H1→H2: "To deliver this offer, we need these skills" |
| H2 Capability | Builds skills, knowledge, structures | H2→H3: "We can do X. Build infrastructure for Y volume." |
| H3 Capacity | Creates infrastructure, throughput, scale | H3→H4: "We can produce Y. Design experience promising Z." |
| H4 Experience | Fulfillment with customer satisfaction | H4→H5: "Here is the experience we deliver. Sell within these parameters." |
| H5 Orders | Converts market interest into revenue | Cash enters the system. |

**Authorization flows rightward (H1→H5) and downward (V5→V1).** A board mandate at V5×H1 authorizes an offer. That offer authorizes capability building. Capability authorizes capacity. Capacity authorizes experience design. Experience authorizes the sales promise. By V1×H5, a salesperson is collecting an order.

**Accountability flows leftward (H5→H1) and upward (V1→V5).** When the salesperson discovers customers want something the offer doesn't include, that discovery becomes a Ticket — classified as one of 5 constraint types — that flows leftward and upward until it reaches the cell that can resolve it. If it invalidates the original offer hypothesis, it flows back to V5×H1.

**Each of the 25 cells has one governing question.** For example, V1×H5 might ask: "Are we converting market interest into paying orders at the rate our experience promises?" If the answer is no, the cell is generating Tickets. If the governing question is unanswered, the cell is failing.

## A4. Four Data Units — The Complete Grammar

Every piece of data in PDGMS is one of exactly four types. There are no others.

### Commitment (vertical, flows downward)

A promise to deliver a specific output by a specific time. Each Commitment links to its parent via `parentCommitmentId`, creating an unbroken chain from V5 to V1.

**Concrete example:** Board mandates "₹4Cr ARR by March 2027" (V5 Commitment). Strategy translates to "Acquire 15 clients at ₹25L ACV" (V4, links to V5). Program TPM designs MicroMap with 14 sprint-days of execution (V3, links to V4). Supervisor assigns "Drishti: create SSOT document by Day 3" (V2, links to V3). Drishti picks it into her daily plan (V1, links to V2).

**Fields:** `commitmentId, programId, parentCommitmentId, vLayer (V1-V5), type (mandate|strategy_brief|micromap|work_assignment|daily_plan_item), description, outputSpec, deadline, status (planned|inProgress|deviated|completed), deviationReason, assignedTo, assignedBy`

### Spec (horizontal, flows rightward)

A set of requirements from one horizontal function to the next. Each Spec has `requested`, `accepted`, and `delivered` fields. The gap between accepted and delivered auto-generates a Ticket.

**Concrete example:** H2 (Capability) issues a Spec to H3 (Capacity): "We can train 10 engineers on the new process. Build production capacity for 200 units/month." H3 accepts and delivers 147 units/month capacity. Gap = 53 units. System auto-generates a constraint Ticket classified as Internal Support, routed to H3's support program for resolution.

**Fields:** `specId, programId, hFrom (H1-H4), hTo (H2-H5), requested, acceptanceCriteria, timeline, accepted, delivered, gap (computed), gapTicketId, status (issued|accepted|fulfilled|gap_flagged)`

### Ticket (accountability, flows leftward and upward)

The unit of organizational friction. Generated when plan diverges from actual. Classified into exactly 5 constraint types:

| Constraint Type | Routes To | Example |
|---|---|---|
| Budget | Finance Support Program | "We need ₹5L for a testing server." |
| Talent | HR Support Program | "We need a senior engineer with Rust experience." |
| Internal Support | Named team's Support Program (as an Order) | "Engineering can't deliver the API by Sprint 3." |
| Assumptions | Vertical escalation (plan revision) | "We assumed 200 leads/month. Actual is 80." |
| Permissions | Vertical escalation (authorization) | "We need sign-off to change the pricing model." |

**The classification IS the diagnosis.** When an employee classifies a block as "Internal Support → Engineering," the system knows the root cause is a cross-functional dependency, not a talent gap or budget issue. This classification happens at the point of friction — not reconstructed in a retrospective.

**Lifecycle:** Open → Classified → Routed → Accepted → Resolved → Confirmed. Timestamps at each transition are diagnostic data (resolution time, queue time, acceptance time).

**Cross-program traceability:** When a Revenue Program raises an Internal Support ticket, it becomes an Order in the target Support Program with its own ticket lifecycle. The chain is: Revenue Program ticket → Support Program order → any further constraints the Support Program encounters. This is how "Engineering can't deliver because Finance won't approve headcount" becomes a traceable data chain, not a rumor.

**Fields:** `ticketId, programId, sprintId, cellRef ("V1×H5"), ticketType (deliverable|constraint), constraintType, label, quantity, description, assignedTo, targetDate, estimatedMinutes, actualMinutes, qaCriteria, qaAssignedTo, source (micromap|l2_created|ad_hoc|constraint_gap), status, completedAt, deliveredAt, sourceTicketId (cross-program), stateTransitions [{from, to, at, by}]`

### Reflection (learning, flows upward)

What was understood and learned. The only data unit that involves human voice input. V1 employees produce daily Reflections (2-minute voice prompt → AI structures into sections). V3 TPMs produce monthly Reflections. V5 Board produces annual Reflections.

**Concrete example:** Drishti speaks: "Today I worked on the SSOT document. I applied First Principles twice when structuring the cold outreach section — had to break down why each message template works before combining them. Hit a block because I need historical conversion data from the BD team — that's an Internal Support constraint. Spent about 4 hours on deep work and 1 hour in a coordination call with marketing. Grateful that the framework library had good examples to work from. Tomorrow I'll finish the qualification section."

The system structures this into:
- **Deliverables:** Auto-populated from ticket transitions (SSOT document: in_progress)
- **Framework claims:** [{labelId: "first_principles", quantity: 2, description: "cold outreach section structuring"}]
- **Process claims:** [] (none claimed today)
- **Constraints:** [{type: "internal_support", description: "Need historical conversion data from BD team"}]
- **Timesheet:** [{category: "deepWork", minutes: 240}, {category: "coordination", minutes: 60}]
- **Narrative:** "Worked on SSOT document, applied First Principles to structure cold outreach section"
- **Gratitude:** "Framework library had good examples"
- **Vision:** "Finish qualification section tomorrow"

**Fields:** `reflectionId, programId, vLayer, authorId, cadence (daily|weekly|monthly|quarterly|annual), narrative, gratitude, vision, frameworkClaims [{labelId, quantity, description}], processClaims, constraintNotes, timesheetEntries [{category, minutes}], linkedTicketIds, linkedCommitmentIds, verificationStatus`

## A5. The Six Axes — What Gets Measured

Every employee is measured across 6 axes. All use Number + Label format ("4 × Blog Posts", "3 × First Principles"). All require verification — no trusted self-claims.

**3 Contribution Axes (what you produce):**

| Axis | Cadence | How It's Measured | Verification |
|---|---|---|---|
| Deliverables | Daily | Ticket state: `in_progress → pending_qa → delivered`. Only `delivered` (QA passed) counts for scoring. | QA person verifies. |
| IP | Weekly | Git-commit model. Program IP (TPM approves) or MyZone (HR approves for career scoring). | TPM/HR approval. |
| KPIs | Monthly | Shared program metrics. Individual contribution tracked. | TPM verifies with official before/after numbers. |

**3 Capability Axes (how you grow):**

| Axis | Cadence | How It's Measured | Verification |
|---|---|---|---|
| Frameworks | Daily claim | Voice or dropdown: "3 × First Principles applied." | L2 or TPM verifies. Not trusted self-report. |
| Processes | Daily claim | Voice or dropdown: "2 × Git Workflow followed." | L2 or TPM verifies. |
| Rituals | Auto-tracked | System events: daily plan created, SD attended, feedback submitted. Employee does NOT claim manually. | System-verified. The word "ritual" never appears in the employee's experience. |

## A6. Three Scoring Systems — Pure Physics, No AI

**Career Runrate** — 3 graphs, updated weekly:
- **Planned:** 20-year trajectory set at onboarding (supervisor edits level + date pairs)
- **Actual:** Weighted composite of all 6 axes from start date to now. Weights are org-configurable. Example: deliverables 0.25, IP 0.15, KPIs 0.15, frameworks 0.20, processes 0.15, rituals 0.10
- **Projected:** Linear regression on actual trajectory, extrapolated and checked against career ladder level eligibility

The gap between Planned and Actual tells the employee: "Your Actual is below Planned because your IP contribution is low (2 commits vs 6 planned) and your framework application is inconsistent (claimed 3 weeks, missed 2)." This is actionable because the inputs are specific. Career Runrate is deterministic — same inputs, same output. Multiple career ladders per org. Per-level criteria org-configurable.

**Health Score** — system-computed weighted composite: capability + contribution + UBS + sup score. Weights configurable by HR. Used by L2 supervisors to identify "who needs attention."

**UBS (Usage-Based Score)** — weekly weighted sum of system participation (ritual events). Not manually claimed. Auto-tracked. The organization sees who is deeply embedded in the work operating system and who is surface-level.

---

# SECTION B: THE TECHNOLOGY

## B1. Architecture — Three Databases, Three Repos

```
┌─────────────────────────────────────────────────┐
│                  NodeBB Server                   │
│                                                  │
│  Routes → Controllers → API → Business Logic     │
│                    │                │             │
│          ┌────────┘                └────────┐    │
│          ▼                                  ▼    │
│  ┌──────────────────┐  ┌───────────────────────┐│
│  │     MongoDB       │  │  PostgreSQL (Prisma)  ││
│  │  Users, Auth,     │  │  31 tables:           ││
│  │  Sessions, Orgs   │  │  programs             ││
│  │  (NodeBB core)    │  │  commitments          ││
│  │                   │  │  specs                ││
│  │  Collections:     │  │  tickets              ││
│  │  - objects        │  │  reflections          ││
│  │  - organizations  │  │  sprints              ││
│  └──────────────────┘  │  micromap_tasks        ││
│                        │  plans, reports        ││
│  ┌──────────────────┐  │  ip_items, ip_commits  ││
│  │      Redis        │  │  kpis, kpi_commits    ││
│  │  Sessions, Cache, │  │  kpi_verifications    ││
│  │  Socket.io,       │  │  labels               ││
│  │  Rate Limiting    │  │  career_snapshots     ││
│  └──────────────────┘  │  career_plans          ││
│                        │  portfolios            ││
│                        │  sup_scores            ││
│                        │  ubs_scores            ││
│                        │  health_scores         ││
│                        │  enablers              ││
│                        │  enabler_events        ││
│                        │  talking_docs          ││
│                        │  documents             ││
│                        │  notifications         ││
│                        │  audit_log             ││
│                        │  org_config            ││
│                        │  onboarding            ││
│                        │  intent_cache          ││
│                        │  precomputed           ││
│                        └───────────────────────┘│
└─────────────────────────────────────────────────┘
```

**Why two databases:** MongoDB handles NodeBB's core (users, authentication, sessions, organizations) using its native key-value abstraction. PostgreSQL + Prisma handles all PDGMS operational data using proper relational tables with foreign keys, indexes, and typed enums. The two never cross within a single module. This is not a compromise — it is the correct architecture. NodeBB chose MongoDB; fighting the platform is worse than living with it. PDGMS data needs relational queries (JOIN a Report to its Reflection to its linked Tickets to their constraint types) that MongoDB cannot efficiently serve.

**Multi-tenancy:** Row-level. Every PDGMS table has `org_id`. Every query filters by it. Org A and Org B share the same PostgreSQL instance but can never see each other's data. Single-tenant enterprise deployment = same code, different connection string.

**The Prisma schema is the type contract.** Both frontend repositories import the schema to generate TypeScript types. When the backend adds a field, the frontend gets a compile-time error if it doesn't handle it. Zero drift by design.

## B2. The Physics-First AI Architecture — Exact Cost Math

Every computation follows a strict hierarchy:

**Layer 1 — Physics (85% of all intelligence).** Database queries, arithmetic, state machines, comparisons, aggregations. Cost: ₹0. Latency: milliseconds. Hallucination: impossible.

Example: "What's Program Alpha's delivery rate?" → `SELECT COUNT(*) FILTER (WHERE status = 'delivered') / COUNT(*) FROM pdgms_tickets WHERE program_id = 'prg_alpha' AND sprint_id = 'spr_003'` → 78.4%. No model needed.

**Layer 2 — Templates (10% of all intelligence).** Sentence banks with data slots. Pre-written by humans. 20-50 variants per section to prevent repetition. Anti-repeat logic ensures the same employee doesn't see the same sentence pattern within 4 weeks.

Example: Weekly report narrative. Template bank has 20+ variants for the deliverables section. The system selects: "This week: {n} deliverables across {p} programs. Delivery rate: {rate}%. {gap_flag}" → "This week: 12 deliverables across 2 programs. Delivery rate: 78%. Note: IP commits below weekly target (2 of 4 planned)."

**Layer 3 — LLM (5% of all intelligence).** Language understanding or generation that Layers 1-2 cannot handle. Cost: real. Latency: seconds. Hallucination: possible but constrained by structured context.

### What uses LLM and what does not — exact breakdown:

| Function | Layer | Calls/month/employee | Model | Cost/call |
|---|---|---|---|---|
| Deliverables in daily report | Physics | 0 | — | ₹0 |
| Framework/process claims | Physics (fuzzy match) | 0 | — | ₹0 |
| Timesheet duration extraction | Physics (regex) | 0 | — | ₹0 |
| Timesheet category (95%) | Physics (keyword map) | 0 | — | ₹0 |
| Timesheet category (5% fallback) | **LLM** | ~20 | Haiku-class | ~₹0.01/call |
| Daily report narrative | Voice capture (Chrome STT) | 0 | — | ₹0 |
| Weekly plan goals | Physics (basket-and-pick) | 0 | — | ₹0 |
| Weekly report narrative | Template Engine | 0 | — | ₹0 |
| Monthly report narrative | Template Engine | 0 | — | ₹0 |
| Portfolio narrative | Template Engine (default) | 0 | — | ₹0 |
| Career path suggestion | Physics (interpolation) | 0 | — | ₹0 |
| Career scoring | Physics (weighted sum) | 0 | — | ₹0 |
| All diagnostic queries | Physics (SQL) | 0 | — | ₹0 |
| Alignment deck connectors | **LLM** | ~3 (TPMs only) | Sonnet-class | ~₹0.50/call |
| **Total DT-managed per L1 employee** | | **~20 fallback calls** | | **~₹2/month** |
| **Total DT-managed per TPM** | | **+3 deck calls** | | **~₹3.50/month** |

### Optional modes (org enables, org pays more):

| Mode | Calls/month/employee | Model | Cost/call | Monthly cost |
|---|---|---|---|---|
| Free-form daily report (voice → LLM extraction) | ~20 | Sonnet-class | ~₹12.50/call | ~₹250/employee |
| Premium portfolio narrative | ~1 | Sonnet-class | ~₹4/call | ~₹4/employee |

### BYOK (org's API key, PDGMS cost = ₹0):

| Feature | What It Does | Cost to DT |
|---|---|---|
| AI Shell | Conversational queries against Context Layer. Intent cache reduces LLM calls ~95% after 6 months. | ₹0 |
| Talking Doc CoPilot | Questions while reading strategic documents. Same mechanics as AI Shell + doc context. | ₹0 |

### The comparison that matters:

A typical "AI-first" SaaS product serving the same functions would make ~31 LLM calls/month per employee at ~₹12/call average = **~₹370/month per employee** in AI inference cost. PDGMS in default mode: **~₹2/month per employee.** This is a **99.5% cost reduction** — not from using cheaper models, but from eliminating unnecessary LLM calls entirely through Physics and Templates.

## B3. The Context Layer — 12 Query Functions (All SQL, No AI)

The AI Shell and CoPilot do not search documents. They execute structured queries against the 31 PostgreSQL tables. The 12 query functions:

| Function | What It Returns | SQL Pattern |
|---|---|---|
| `get_program(id)` | Program identity, people, config, status | Single row lookup + JSON field access |
| `get_commitments(programId, vLayer?)` | Commitment chain with parent-child tree | Recursive CTE |
| `get_specs(programId)` | Spec chain H1→H5 with gap status | Sequential join on hFrom/hTo |
| `get_open_tickets(programId, constraintType?)` | Active tickets filtered by type | WHERE + GROUP BY |
| `get_ticket_history(programId, sprintRange?)` | Historical ticket data across sprints | Range query on timestamps |
| `get_constraint_heatmap(programId)` | % distribution by constraint type | GROUP BY constraintType, COUNT |
| `get_reflections(userId, cadence?, dateRange?)` | Learning corpus for an individual | Filter + paginate |
| `get_cross_program(userId)` | All programs a user participates in, with their tickets/commitments | Multi-table JOIN |
| `get_dependency_status(supportProgramId)` | Open orders from revenue programs | Cross-program JOIN on sourceTicketId |
| `get_cycle_times(programId, constraintType?)` | Avg resolution time per constraint per cell | AVG on timestamp diffs |
| `get_support_load(orgId)` | Open orders per support program | COUNT GROUP BY routedTo |
| `get_resolution_library(constraintType, cellRef?)` | Historical resolutions that worked | Pattern matching on resolved tickets |

The **Intent Cache** sits between the user's question and these queries. When a user asks "What's our biggest bottleneck?", the system:
1. Checks intent cache for matching pattern → if found, executes stored query function → returns result
2. If not found, sends question to LLM (BYOK) for query translation → LLM returns function call → system executes → caches the intent → returns result

After 6 months of usage, ~95% of queries hit the cache. The LLM is called only for genuinely novel questions. Cost trends toward ₹0 over time.

## B4. Data Volume at Scale

For a 100-employee organization running 3 programs with 2-week sprints:

| Entity | Records/month | Records/year | Storage |
|---|---|---|---|
| Tickets | ~1,500 (15/employee × 100) | ~18,000 | ~5MB |
| Reflections | ~2,200 (22 working days × 100) | ~26,400 | ~15MB |
| Commitments | ~300 (chain depth × programs × sprints) | ~3,600 | ~1MB |
| Plans | ~2,600 (daily+weekly+monthly × 100) | ~31,200 | ~8MB |
| Reports | ~2,600 | ~31,200 | ~20MB |
| Career Snapshots | ~400 (weekly × 100) | ~4,800 | ~2MB |
| Audit Log | ~15,000 (every state change) | ~180,000 | ~50MB |
| **Total** | **~24,600** | **~295,200** | **~101MB** |

At 1,000 employees: ~2.95M records/year, ~1GB storage. PostgreSQL handles this trivially on a single instance. No sharding, no partitioning, no distributed database needed until an organization exceeds ~10,000 employees.

---

# SECTION C: THE ECONOMICS

## C1. Unit Economics — Worked Example

**Customer: 100-employee Indian manufacturer, default tier.**

| Cost Component | Monthly | Calculation |
|---|---|---|
| PostgreSQL hosting (managed) | ₹3,000 | Single db.t3.medium RDS instance |
| Redis hosting (managed) | ₹1,500 | Single cache.t3.micro ElastiCache |
| NodeBB application server | ₹3,000 | Single t3.medium EC2 |
| LLM inference (DT-managed) | ₹200 | 100 employees × ₹2/month |
| **Total cost of serving** | **₹7,700** | |

| Revenue Component | Monthly | Calculation |
|---|---|---|
| Subscription at ₹500/employee/month | ₹50,000 | 100 × ₹500 |
| **Gross margin** | **₹42,300 (84.6%)** | |

**At 1,000 employees (same customer or multiple):**

| Cost Component | Monthly | Calculation |
|---|---|---|
| PostgreSQL hosting | ₹8,000 | Upgraded to db.r5.large |
| Redis hosting | ₹3,000 | Upgraded |
| Application servers (2) | ₹6,000 | Load-balanced pair |
| LLM inference | ₹2,000 | 1,000 × ₹2 |
| **Total cost of serving** | **₹19,000** | |

| Revenue Component | Monthly | Calculation |
|---|---|---|
| Subscription at ₹500/employee/month | ₹5,00,000 | 1,000 × ₹500 |
| **Gross margin** | **₹4,81,000 (96.2%)** | |

**The critical insight:** Infrastructure costs scale sub-linearly (10× users = 2.5× infra cost) while revenue scales linearly. LLM cost is ₹2/employee/month regardless of scale. This inverts the typical AI SaaS cost curve where AI inference erodes margins as usage grows.

## C2. Why Gross Margin Improves With Scale (Not Degrades)

In a typical AI SaaS company:
- 100 users: Revenue ₹50K, AI cost ₹37K (₹370/user), Infra ₹8K → Margin 10%
- 1,000 users: Revenue ₹5L, AI cost ₹3.7L, Infra ₹19K → Margin 24%
- 10,000 users: Revenue ₹50L, AI cost ₹37L, Infra ₹50K → Margin 25% (plateau)

In PDGMS:
- 100 users: Revenue ₹50K, AI cost ₹200, Infra ₹7.5K → Margin 84.6%
- 1,000 users: Revenue ₹5L, AI cost ₹2K, Infra ₹17K → Margin 96.2%
- 10,000 users: Revenue ₹50L, AI cost ₹20K, Infra ₹50K → Margin 98.6%

The difference is structural. PDGMS's AI cost is ~₹2/employee/month because 95% of intelligence is Physics (₹0) and Templates (₹0). A competitor building the same features with "LLM for everything" cannot replicate this margin without re-architecting their entire product.

## C3. Three Revenue Streams

**Stream 1 — Consulting (current, ₹4.5L MRR).** DeepThought places Fellows inside client organizations. The Fellow uses PDGMS as their work operating system. The client experiences the product through the Fellow's work before they buy the platform. This is the land strategy.

**Stream 2 — Platform subscription (target, ₹4Cr ARR roadmap).**
- Default tier: ₹500/employee/month. Full PDGMS workspace, Physics scoring, Template narratives.
- Enhanced tier: ₹750/employee/month. Adds free-form voice report (LLM), premium portfolio.
- Enterprise tier: Custom. Adds AI Shell (BYOK), Talking Docs, single-tenant, custom ladders.

**Stream 3 — GTG (Grow-to-Grow) programs.** Structured implementation programs that help organizations adopt PDGMS. Combines training, configuration, and first-sprint handholding. Revenue from program fees, with platform usage embedded.

## C4. The 150 Assumptions as IP Moat

The frozen specification contains 150 assumptions (A1-A150) covering every product decision. Examples:

- A19: Exactly 5 constraint types. Fixed. Universal. Not configurable. This is a design decision that took 15 years of consulting to validate — organizations that allow free-text constraint descriptions never build useful diagnostic patterns.
- A29: ALL claims use Number + Label format. Not free text. This enables arithmetic on organizational data ("4 × First Principles + 2 × MECE = 6 framework applications this week"). Free text cannot be summed, compared, or trended.
- A55: Only `delivered` (QA passed) counts for career scoring. `pending_qa` does not. This prevents gaming where employees mark tasks complete without quality gates.
- A87: All 6 axes require verification. No trusted self-claims. This is the difference between a self-reported engagement survey and a physics-grade measurement system.

A competitor can replicate the technology. They cannot replicate the 150 design decisions that determine what data to capture, how to structure it, and what constraints to enforce. These decisions are the codification of how organizations actually work — validated across manufacturing, tech, and services clients over 15 years.

---

# SECTION D: THE MARKET

## D1. Target Customer Profile

**Primary:** Indian manufacturing SMEs, ₹50Cr-₹500Cr revenue, founder-led, 50-500 employees.

**Why this segment:**
- Real operational complexity (multiple product lines, supply chains, customer segments) but no organizational infrastructure to manage it systematically
- Founder-dependent: the founder IS V4-V5 (strategy and goals), often V3 (program management), and frequently V1×H5 (key sales relationships). When the founder is unavailable, the organization drifts.
- Cannot afford consulting: a ₹100Cr company cannot justify a ₹1Cr McKinsey engagement, but desperately needs the diagnostic capability
- AI-curious but AI-confused: they hear AI will transform their business but have no structured context to make AI useful

**Qualification proxies:**
- Product/service hardness: how few competitors can make what this company makes. Hard-to-replicate = capability-building organization. Commodity = price competition. PDGMS creates value for the former.
- Pitch audience: does the website speak to a technical decision-maker or a procurement buyer? Technical audiences signal capability orientation.
- Publicly visible data systematically undervalues the best MSME targets. A ₹100Cr manufacturer with AI-enabled operations and a PE raise for R&D may appear as a low-priority target based on internet data alone.

## D2. Competitive Positioning — Specific Differences

**vs. McKinsey/Bain/BCG:** They charge ₹50L-₹2Cr for a periodic diagnosis that is outdated in 3 months. PDGMS delivers continuous diagnosis that updates with every ticket, every reflection, every constraint classification. The consulting engagement is episodic. PDGMS is continuous. The consulting deck is a narrative someone constructed. PDGMS data is timestamps from state transitions.

**vs. Monday.com/Asana/Jira:** These track tasks with statuses. A Jira ticket has `status: Done`. A PDGMS ticket has: `status: delivered, constraintType: internal_support, routedTo: engineering_support, resolutionTime: 18 days, qaAssignedTo: usr_tarun, deliveredAt: 2026-03-08T14:22:00Z, stateTransitions: [{from: pending_qa, to: delivered, at: ..., by: usr_tarun}]`. The PDGMS ticket tells the organization WHY it was blocked, WHERE the block was resolved, HOW LONG it took, and WHO verified the output. The Jira ticket tells you it's done.

**vs. Lattice/15Five/Culture Amp:** These measure engagement through surveys ("On a scale of 1-5, how engaged do you feel?"). PDGMS measures engagement through work. UBS is computed from system events, not self-reported feelings. Career Runrate is computed from verified deliverables, not manager impressions. The constraint heatmap reveals structural problems that no survey question can diagnose.

**vs. Microsoft Copilot/Google Duet:** These add AI to existing (unstructured) workflows. PDGMS restructures the workflow so AI has structured context. A copilot reading PDGMS data answers "Why did Program Alpha miss its target?" with timestamped constraint chains. A copilot reading email threads answers the same question with a summary of what people said about why they think it might have missed.

---

# SECTION E: CURRENT STATE AND ROADMAP

## E1. What's Built (March 2026)

| Component | Status | Details |
|---|---|---|
| Backend (NodeBB + Prisma) | 100% code-complete | 31 models, 27 enums, 26 business logic files, 7 state machines, audit trail |
| DB Migration (MongoDB → PostgreSQL) | 100% code-complete | Prisma schema frozen. Deploy-time step: `npx prisma migrate dev` |
| L1 Frontend (employee workspace) | 100% code-complete | 13 modules, 90/90 checklist items, mock data, 0 TypeScript errors |
| L3 Frontend (TPM workspace) | Migration plan approved | 6-phase plan, Pages Router → App Router, OSDContext → Jotai |
| LLM Microservice | Architecture designed | 6 services specified. Physics-first audit complete. |
| Seed Data | 170 records across 18 entities | Org config, labels, enablers, programs, sprints, tickets, commitments, reflections, IP, KPIs, scores |

## E2. What's Next

| Milestone | Target | Key Deliverable |
|---|---|---|
| PostgreSQL + Redis running | Week 1 | `docker run postgres:16` + `docker run redis:7` + `npx prisma migrate dev` |
| L3 frontend migration | Weeks 2-5 | 8 existing routes migrated to App Router, OSDContext retired, Phase 6 new views |
| Frontend-backend integration | Week 6 | Uncomment ~40 API calls in L1 frontend, fix wiring mismatches |
| First pilot customer on platform | Week 8 | Fellow-led deployment, real data flowing through PDGMS |
| LLM Microservice deployment | Week 10 | 6 services live, BYOK configured for pilot customer |

## E3. The Closing Argument

PDGMS is not a feature added to existing workflows. It is the replacement of the organizational nervous system — the informal information flows (corridor conversations, meeting notes, Slack threads, WhatsApp groups) — with a structured system that produces diagnostic data as a byproduct of work.

The 5×5 grid, the four data units, the five constraint types, the six axes, the physics-first AI architecture, and the 150 frozen assumptions are not a product roadmap. They are a codification of how organizations actually work — built from 15 years of consulting experience, stress-tested across 30 review rounds, and implemented as a software system where every design decision has a specific rationale.

The company that owns the organizational context layer owns the most valuable input to every AI system deployed in that organization. That is the position PDGMS occupies.