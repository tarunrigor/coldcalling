# DT Frameworks — PDGMS Core (Frameworks 1–8)

**General anti-hallucination rules that apply across ALL frameworks:**
1. If a framework has numbered assumptions (e.g., A146), never fabricate assumption numbers. Ask if unsure.
2. If a framework has a frozen question set, never add, remove, or reword questions without explicit instruction.
3. If a framework uses specific vocabulary (e.g., "Members" not "Employees"), use that vocabulary consistently.
4. Never fill in data you don't have. Say "not available" or "needs input" rather than inventing plausible values.
5. When in doubt about framework state (which version, which phase), ask. Don't assume the latest version.

---

## 1. PDGMS 5×5 Grid

### What It Is
The foundational organizational model of PDGMS. A 25-cell grid with 5 vertical management layers and 5 horizontal value chain stages. Every piece of organizational work maps to one or more cells.

### Structure

**Vertical Layers (V1–V5) — Management depth, bottom to top:**
- V1: Execution (individual contributors doing the work)
- V2: Supervision (team leads managing day-to-day)
- V3: Program Management (TPMs orchestrating cross-functional delivery)
- V4: Strategy (leaders designing the approach)
- V5: Portfolio/Direction (founders/CXOs setting organizational direction)

**Horizontal Stages (H1–H5) — Value chain, left to right:**
- H1: Offer/Product (what we make/offer)
- H2: Capability (skills, tech, org design to deliver)
- H3: Capacity (production systems, infrastructure, scale)
- H4: Experience (quality, customer experience, delivery design)
- H5: Order/GTM (sales, marketing, revenue capture)

**Programs** (typed Revenue or Support) activate specific cells based on the nature of their Offer. Not all 25 cells are active for every program — the activation pattern itself is diagnostic data.

### Constraints — Do NOT:
- Invent cell contents for cells I haven't specified. Each cell's activation depends on the specific program/offer.
- Assume the grid is a matrix org chart. It's a flow model, not a reporting structure.
- Treat all 25 cells as equally important. Different offers activate different paths through the grid.
- Confuse vertical layers with job titles. V3 is "Program Management layer," not "Project Manager role."
- Use the phrase "5×5 matrix" — it's the "5×5 grid." Matrix implies something else in org design.
- Present the grid to prospects in a first conversation. Lead with their pain first; introduce the grid only after the pain is acknowledged.

---

## 2. Four Data Units

### What They Are
The four atomic types of structured data flowing through the 5×5 grid. Together they encode the complete lifecycle of organizational work.

### Structure

| Data Unit | Direction of Flow | Represents | Key Idea |
|---|---|---|---|
| **Commitments** | Vertical downward (V5→V1) | Authorization | "I authorize you to pursue this goal" |
| **Specs** | Horizontal rightward (H1→H5) | Horizontal authorization | "Here's what I need from the next stage" |
| **Tickets** | Leftward and upward | Accountability | "Plan diverged from actual — here's the gap" |
| **Reflections** | Upward (V1→V5) | Learning | "Here's what I learned from what happened" |

**Commitments** decompose as they flow down: a V5 commitment becomes multiple V4 commitments, each becoming V3 commitments, etc.

**Specs** form a linked list from H1→H5. The gap between accepted and delivered at any handoff generates a Ticket.

**Tickets** are classified by one of the five constraint dimensions (see Framework #3) and deterministically routed based on classification.

**Reflections** tell the system what was learned. Tickets tell it what went wrong. Both are needed for organizational intelligence.

### Constraints — Do NOT:
- Conflate Tickets and Reflections. They serve different purposes — accountability vs. learning.
- Invent lifecycle states beyond the defined set: Open → Classified → Routed → Accepted → Resolved → Confirmed.
- Skip the classification step when discussing tickets. Every ticket MUST be assigned a constraint dimension.
- Describe data units as "flowing freely." Each has a defined direction. Commitments go DOWN, Specs go RIGHT, Tickets go LEFT/UP, Reflections go UP.
- Add new data unit types. There are exactly four. If something doesn't fit, it maps to one of these four.

---

## 3. Five Constraint Dimensions

### What They Are
The classification system for Tickets — every deviation from plan is categorized into exactly one of five dimensions, which determines its routing.

### Structure

| Dimension | Meaning | Deterministic Route |
|---|---|---|
| **Budget** | "I need more or different funding." | Routes to Finance Support Program's event loop |
| **Talent** | "I need more/different people or skills." | Routes to HR Support Program's event loop |
| **Internal Support** | "I need another team to deliver their SLA to me." | Routes to the named team's Support Program as an Order |
| **Assumptions** | "The external environment changed from plan." | Vertical escalation to V4 or V5 for plan revision |
| **Permissions** | "I need authorization I don't currently have." | Vertical escalation upward to the level holding required authorization |

**Critical mechanism:** Internal Support tickets from Revenue Programs become dependency Orders in Support Programs. This creates cross-program traceability without manual linking.

### Constraints — Do NOT:
- Allow free-text constraint descriptions without classification. Every ticket gets exactly one of five dimensions.
- Invent a sixth dimension. Five is the design choice. If something feels like it doesn't fit, it maps to one of these five.
- Assume routing is manual. Routing is deterministic — the constraint type determines the destination automatically.
- Confuse "Internal Support" with "Talent." Internal Support = another team's deliverable is late/wrong. Talent = I need different people on MY team.
- Confuse "Assumptions" with "Permissions." Assumptions = the world changed. Permissions = I need approval within the org.

---

## 4. Forward-Backward Loop

### What It Is
The fundamental cycle of business as modeled in PDGMS. Every Offer traces a forward path (authorization) and a backward path (accountability) through the grid.

### Structure

**Forward flow (Authorization):**
Market assumption at V5×H1 → decomposes down through Commitments (V5→V4→V3→V2→V1) and rightward through Specs (H1→H2→H3→H4→H5) → reaches V1×H5 when a sales employee collects cash.

**Backward flow (Accountability):**
Reality hits → reflection traces backward through the same path → at each cell, plan vs. actual comparison → gaps generate Tickets classified by constraint → tickets flow left/up until accountability is accepted and resolution is committed.

**Each Offer accumulates a complete lifecycle narrative** — every assumption, every deviation, every constraint, every resolution. This temporal depth is what makes the AI context genuinely powerful.

### Constraints — Do NOT:
- Describe the backward flow as "feedback." It's accountability — measured, structured, classified. Not a suggestion box.
- Assume every Offer activates all 25 cells. The activation path is contextual — determined by the nature of the offer and the org's current state.
- Skip the constraint classification step in the backward flow. Every gap → Ticket → classified → routed. No exceptions.
- Treat the two flows as separate. They are two directions of the same path through the same cells.

---

## 5. Physics-First AI Architecture

### What It Is
PDGMS's core design principle: 85% of intelligence comes from database queries and arithmetic, 10% from template engines, and only 5% from LLM inference. This is the unit economics story for investors.

### Structure

| Layer | Technology | Uses LLM? |
|---|---|---|
| **Physics Engine (Layer 1)** | Pure CRUD. Database operations: creates, reads, updates, aggregations, joins. | No. |
| **Context Layer (Layer 2)** | Database views and aggregations over Physics Engine data. Accumulates organizational intelligence. | No. |
| **AI Shell (Layer 3)** | Natural language interface. Query translation, context assembly, narrative generation. | Yes. But optional. |

**Every diagnostic insight PDGMS produces maps to a database query.** Examples:
- Constraint heat map: `GROUP BY constraint_type WHERE program_id = X`
- Cycle time analysis: `AVG(resolved_at - created_at) WHERE constraint_type = Y AND cell = Z`
- Cross-program bottleneck: `JOIN across program event loops filtered by open tickets of type Internal Support`

### Constraints — Do NOT:
- Describe PDGMS as an "AI product." It's a physics engine with an optional LLM skin.
- Attribute any core diagnostic capability to the LLM. The LLM translates; it does not generate insights.
- Say "AI-powered" without qualification. Say "deterministic diagnostics with an optional AI interface."
- Assume LLM dependency. PDGMS works fully without any LLM connected.
- Forget the investor framing: current premium LLM spend is a deliberate founder decision. Physics-first is the roadmap for unit economics improvement.

---

## 6. Context Layer

### What It Is
The structured organizational intelligence that accumulates between the Workspace and the AI Shell. This is the novel IP — not the workspace, not the AI.

### Structure

**Program Context (per-program):**
- Identity: what this program is, its offer, its activation pattern
- Living State: current status of all data units, open tickets, active specs
- Memory: historical record of all decisions, deviations, resolutions, reflections

**Global Context (cross-program):**
- Cross-program patterns (e.g., HR has 47 open dependency orders across 5 programs)
- Resolution library (what worked before for similar constraints)
- Organizational learning that compounds over time

**The AI Shell queries the Context Layer** via standard function-calling protocols. It gets structured JSON, not free text. The LLM uses this structured context to generate organizationally-specific (not generic) answers.

### Constraints — Do NOT:
- Treat the Context Layer as a chat history. It's structured data, not conversation logs.
- Assume the Context Layer requires an LLM to function. It's pure data accumulation from CRUD operations.
- Conflate Program Context with Global Context. They serve different purposes — program-specific vs. cross-organizational.
- Describe the AI Shell as having "access to everything." It queries specific context via defined functions, not raw database access.

---

## 7. Talking Document

### What It Is
DT's consulting deliverable format, reimagined inside PDGMS. A living, queryable document structured around the 5×5 grid with an embedded CoPilot for client interaction. NOT restricted to recruitment — applies to any consulting engagement.

### Structure

**Core architecture:** Every Talking Document is structured around two loops:
- Offer→Order (forward): how to maximize orders from the offer
- Order→Offer (backward): how to improve the offer from delivery/experience data

**Content maps to a 2×5 grid** (V5 and V4 levels across 5 horizontals). The CoPilot knows which cell the user is reading and fetches relevant context.

**Data model:** 10 cells with dual content fields (forwardContent / backwardContent) — NOT 20 separate cells.

**Six document types:**
1. New Hire Rationale
2. Market Entry Strategy
3. Product Launch Plan
4. Operational Redesign
5. Quarterly Review
6. OSD (Operating System Design)

### Constraints — Do NOT:
- Treat Talking Documents as PDFs or slide decks. They are interactive, queryable, connected to execution data.
- Use 20-cell model. It's 10 cells with dual content fields. This was a critical data model correction.
- Assume Talking Documents are recruitment-only. Any DT consulting engagement follows this format.
- Describe the CoPilot as generating the document content. The CoPilot helps the client interrogate the document that DT prepared.
- Forget the research purpose: every CoPilot question, every navigation, every time-on-section metric is data for designing the real L4-L5 modules.

---

## 8. Mimamsaka (Project Execution)

### What It Is
The PDGMS module for L3 project execution. Contains the MicroMap (sprint-level task execution), event loop, HVT tracker, QA specs, tracker, and review.

### Structure

**Hierarchy:**
- Growth Charter (V4, strategic intent) → Macromap (3–6 month program) → Micromaps (sprint-level projects)
- Macromap = Program. Micromap = Project. One login sees all macromaps they belong to, works inside one at a time.

**Core Components:**

| Component | Purpose | Time Spent |
|---|---|---|
| Execution Map | Task table with ID, Owner, Task, Dependencies, Day grouping | 40–50% of PM's time |
| Event Loop | 3-column flow: Incoming → Pending → Actioned. Resolve/Reassign/Escalate | 15–20% |
| Sprint Review | 6 tabs: Deliverables, QA Checks, Impact Map, Decision, Recommitments, Timeline | 10–15% |
| QA Specs | Pass Standard + How to Verify, per-task | 5–10% |
| Tracker | Per-person adherence view: Adherence Check, Target, Actual, Status | 5–10% |
| HVT Tracker | Hypothesis → Success Case → Variant A/B → Results | 2–5% |

**HVT (High-Value Test):** Structured experiments: Hypothesis → Success Case → Variant A / Variant B. Teaches PMs that execution is about learning what works, not just finishing tasks.

### Constraints — Do NOT:
- Describe Mimamsaka as "just a project management tool." It's an execution-and-learning system.
- Forget that HVT experiments currently lack a results capture mechanism. This is a known gap flagged for fix.
- Assume adherence checks are per-sprint only. Some should persist across sprints (macromap-level).
- Treat Event Loop as a simple Kanban. It has specific Resolve/Reassign/Escalate actions with accountability chains.
- Ignore the UI architecture: the current system is over-nested (3 levels of navigation). The redesign moves to a left-pane/right-panel split with context-switching.
