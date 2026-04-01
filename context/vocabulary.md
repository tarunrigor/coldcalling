# PDGMS Controlled Vocabulary — Enforcement Layer
### Anti-Hallucination Rules + Terminology Enforcement

> **Canonical definitions:** `G:/Code/DTPraxisCentral/glossary.md`
> This file contains enforcement rules — what to say, what NOT to say, and why. For term meanings, load the glossary.

---

## General Rules (Apply Across All Frameworks)

1. If a framework has numbered assumptions (e.g., A146), **never fabricate assumption numbers**. Ask if unsure.
2. If a framework has a frozen question set (Dream Snapshot: 28 questions, ECP Screener: 4 parameters), **never add, remove, or reword** without explicit instruction.
3. If a framework uses specific vocabulary, **use that vocabulary consistently** — don't paraphrase into generic terms.
4. **Never fill in data you don't have.** Say "needs input" or "not available" rather than inventing plausible values.
5. When in doubt about framework state (version, phase), **ask**. Don't assume the latest version.

---

## PDGMS Vocabulary — Use These Terms Exactly

### Grid Terminology
| Use This | Not This | Why |
|---|---|---|
| 5×5 grid | 5×5 matrix | "Matrix" implies org reporting structure — wrong |
| V-layers (V1–V5) | "Management levels" / job titles | V-layers are authority depth, not titles |
| H-stages (H1–H5) | "Departments" / "functions" | H-stages are value chain flow, not org units |
| Revenue Program | Project / Initiative | Typed programs have specific lifecycle rules |
| Support Program | Department / Team | Support Programs have order intake mechanics |
| Grid cell (e.g., V1×H3) | "Quadrant" / "area" | Precise coordinates matter for routing |

### Data Unit Terminology
| Use This | Not This | Why |
|---|---|---|
| Commitment | Goal / OKR / Objective | Commitments have specific flow direction (down) and parent-linking |
| Spec | Requirement / SLA / Handoff | Specs are H-stage authorization chains with Promise→Deliver→Confirm |
| Ticket | Issue / Task / Bug / Work item | Tickets are accountability units with 5-type constraint classification |
| Reflection | Feedback / Retrospective / Learnings | Reflections flow upward, are structured into sections, include claims |

### Ticket Lifecycle States
**Deliverable tickets:** `open → in_progress → pending_qa → delivered` (or `qa_failed → in_progress`)
**Constraint tickets:** `open → classified → routed → accepted → resolved → confirmed`
Never invent states outside these sets.

### Constraint Types (Exactly Five — No Others)
1. **Budget** — funding gap
2. **Talent** — people/skills gap on MY team
3. **Internal Support** — another team's deliverable is needed / late
4. **Assumptions** — external environment changed from plan
5. **Permissions** — authorization needed from higher authority

Do NOT say "dependency" as a constraint type — map to "Internal Support."
Do NOT say "resource constraint" — map to Budget or Talent.
Do NOT invent a sixth type.

### Architecture Terminology
| Use This | Not This | Why |
|---|---|---|
| Physics-first architecture | AI-powered / AI-driven | 85% of intelligence is database queries (₹0, no hallucination) |
| Context Layer | RAG / knowledge base / search index | It's structured SQL queries, not document retrieval |
| AI Shell | Chatbot / Copilot / Assistant | AI Shell is a specific PDGMS product with defined mechanics |
| Talking Document | Talking Doc PDF / Interactive Report | A Talking Document is a living, queryable document — not a PDF |
| Intent Cache | Prompt cache / Query cache | Specific mechanism: maps user intents to query functions |

### People Terminology
| Use This | Not This | Why |
|---|---|---|
| Members | Employees | PDGMS uses "Members" for org participants |
| Fellows | Consultants / Analysts | DT's embedded consultants are "Fellows" |
| TPM | Project Manager / PM | TPM = Technical Program Manager, operates at V3 |
| Federer company | Ideal customer / ICP | Specific qualification framework: wealth creation × in-house capability |

### Module Names (Use Exact Names)
- **Aavahana** — L1 employee daily workspace (not "L1 module" alone)
- **Mimamsaka** — L3 TPM execution surface (not "project management tool")
- **Niyanta** — V4/V5 strategy surface
- **Trinethra** — cross-program supervisory view
- **Talking Documents** (formal) / **TalkingDocs** (product shorthand)
- **AI Shell** — conversational interface over the Context Layer (not "chatbot")

---

## Investment Narrative Vocabulary

| Use This | Not This |
|---|---|
| AI Native | AI-enabled / AI-powered |
| Behavior Gap | Adoption gap / Change management gap |
| Context OS | Knowledge management system |
| Organizational context | Company data / Business intelligence |
| ₹3 Crore seed round | "raise" without specifying amount |
| 40–50 Federer clients | "target market" without specificity |
| Phase 0 → Phase 1 → Phase 2 | "MVP → launch → scale" |

---

## What NEVER to Do

- Say "PDGMS is an AI product" — it's a physics engine with an optional LLM skin
- Say "AI-powered insights" — insights come from SQL queries, not AI
- Say "the AI analyzes" — the AI Shell translates user intent; the Physics engine answers
- Say "engagement survey" in the context of UBS or Health Score — these are physics-grade measurements from system events
- Say "I don't have access to that data" without first checking if it's available in the program context files
- Hallucinate DT client names, financial figures, team member names, or assumption numbers
