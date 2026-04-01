# DeepThought — Company Context

## What DeepThought Is
DeepThought builds PDGMS — the AI Execution Workspace + Context OS for organizations that want to become AI Native. Not a project management tool. Not an HR tool. Not an AI copilot. A replacement for the organizational nervous system — the informal information flows (Slack, WhatsApp, corridor conversations, meeting notes) — with a structured operating system that produces diagnostic data as a byproduct of work.

**One sentence:** PDGMS is a SaaS platform that structures daily operations on a 5×5 grid, producing four atomic data types (Commitments, Specs, Tickets, Reflections) that give AI models structured organizational context instead of unstructured documents.

## The Product: PDGMS

**Architecture:**
- 5×5 grid (V1–V5 authority layers × H1–H5 value chain functions)
- 4 data units: Commitment (vertical), Spec (horizontal), Ticket (accountability), Reflection (learning)
- 6 measurement axes: Deliverables, IP, KPIs (contribution) + Frameworks, Processes, Rituals (capability)
- 3 scoring systems: Career Runrate, Health Score, UBS
- Physics-first AI: 85% database queries + 10% templates + 5% LLM = ₹2/employee/month AI cost vs. ₹370 industry average
- Context Layer: 12 SQL query functions (no RAG, no document retrieval — structured data)
- AI Shell: natural language interface over the Context Layer (BYOK, optional)
- Talking Documents: queryable consulting deliverables with embedded CoPilot

**Modules (frontend):**
- Aavahana: L1 employee daily workspace
- Mimamsaka: L3 TPM program execution (Execution Map, Event Loop, Sprint Review, HVT, QA Specs, Tracker)
- Niyanta: V4/V5 strategy surface
- Trinethra: cross-program supervisory view
- Admin: governance and configuration

**Technical stack:**
- Backend: NodeBB (auth + MongoDB) + PostgreSQL/Prisma (31 tables, 27 enums) + Redis
- Frontend: React (Next.js, Pages Router → App Router migration in progress)
- 100% backend code-complete (March 2026). L1 frontend 100% complete. L3 migration in progress.

## Team
- **Tarun** — CEO, PDGMS architect, 15 years of R&D
- **Gopala Krishna** — (engineering/product)
- **Yugandhar Reddy** — (engineering/product)
- **Hariharan Anand** — (engineering/product)

## Revenue (March 2026)
- ₹60–65L SaaS ARR from existing behavioral tools (Threadbuilder, Rigorbuilder)
- ₹4.5L MRR from consulting stream (Fellows placed in client organizations)
- 6+ years co-built with clients, 3+ year client retention

## The Raise
- **Target:** ₹3 Crore seed round
- **Use:** Launch PDGMS AI platform, acquire 40–50 Federer clients, reach ₹6Cr ARR
- **SSOTs:** `SSOTs/DT_SeedDeck_v10.md`, `SSOTs/investmentnarrative.md`, `SSOTs/technofinancialSSOT.md`

## Ideal Customer: The Federer Company
Federer = wealth creation capability × in-house capability building
- Indian manufacturing SME, ₹50Cr–₹500Cr revenue
- Founder-dependent (founder IS V4–V5, often V3, frequently V1×H5 on key sales)
- Cannot afford McKinsey but desperately needs the diagnostic capability
- AI-curious but AI-confused — hears AI will transform their business but has no structured context
- Examples: Kreative Organics (active, ₹10L/yr, 3+ years), clients in ring 1–2

## Competitive Positioning
- **vs. Monday/Asana/Jira:** Tracks WHY work got blocked, not just status
- **vs. McKinsey:** Continuous diagnosis (every ticket, every day) not episodic ₹1Cr engagement
- **vs. Lattice/15Five:** Measures engagement through work events, not self-reported surveys
- **vs. Microsoft Copilot:** Restructures work so AI has context, not just AI layered on existing chaos

## Current Roadmap (March 2026 → Q2 2026)
| Week | Milestone |
|---|---|
| 1 | PostgreSQL + Redis running, Prisma migrate dev |
| 2–5 | L3 frontend migration (App Router, Jotai) |
| 6 | Frontend–backend integration (L1: ~40 API calls) |
| 8 | First pilot customer on live platform |
| 10 | LLM Microservice deployment (6 services) |
| Ongoing | AI Shell Simulation (this repo) → AI Shell product spec |
| Parallel | ₹3Cr seed round close |

## Key IP
150 frozen assumptions (A1–A150) encoding every product design decision. Cannot be replicated by copying the technology — only by replicating 15 years of consulting experience across Indian organizations.
