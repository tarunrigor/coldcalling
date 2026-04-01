# Ticket: DT-TRN-TKT-001
**Type:** Deliverable
**Program:** dt-transition
**Workstream:** WS-3 (Agreement Layer) → H3 (Fellow Selection Process)
**Cell:** V4×H3 (execution-level talent/capability system)
**Sprint:** ad_hoc
**Priority:** HIGH

---

## What

Redesign the developer hiring process at DT to front-load the viva-style evaluation — so candidates who are narrowly technical self-select out at the interview stage, not after onboarding.

**The problem being solved:**
Developers hired at DT consistently arrive with a misread of the role. They categorize DT as a "non-technical job" because the rigor is invisible to them — it lives at the Psychology × Business × Tech intersection, not in stack complexity or algorithmic sophistication. Their ego flares when evaluated on unfamiliar terrain. They fall flat in Tarun's viva despite Tarun not having coded since 2012 — because the viva tests first principles and cross-domain reasoning, not implementation pattern recall.

The result: wrong hires, cultural friction, early exits, and Tarun's time wasted on vivas that shouldn't have reached that stage.

**The root cause:**
DT's hiring process currently mirrors the market default: screen on stack, then culture-fit at the end. This filters for exactly the wrong thing — narrow technical depth — and surfaces the mismatch too late.

## Output Spec

A rebuilt Developer/Fellow Selection Process (`programs/dt-transition/outputs/fellow-selection/developer-selection-v1.md`) that includes:

**Stage 1 — Reality Setting (before any technical screen)**
- A written brief sent to candidates: what DT actually does, what Full Stack Builder means here, what a typical week looks like, what Tarun's viva tests
- Purpose: self-selection. Candidates who are only here for a coding job opt out without wasting anyone's time.

**Stage 2 — Cross-Domain Assignment (replaces LeetCode screen)**
- A short assignment that requires connecting a technical decision to a product outcome to a user psychology insight
- Evaluated on: reasoning quality, intellectual curiosity, ability to hold multiple domains simultaneously
- Not evaluated on: syntactic correctness, framework knowledge, implementation speed

**Stage 3 — Viva (Tarun or V4 delegate)**
- First principles probing — not "how do you implement X" but "why is X the right approach given the system's goals"
- One mandatory question from outside their domain (e.g., a business model question to a frontend dev)
- Scored on: intellectual honesty, depth of reasoning, comfort with "I don't know"

**Stage 4 — Cultural Alignment Check**
- Has the candidate spent serious time in a non-technical domain? (psychology, economics, design, philosophy, literature — anything that builds cross-domain mental models)
- Are they attracted to the problem or the stack?
- Do they have a learning orientation or a credential orientation?

Done = process documented, reviewed by Tarun, and applied to the next developer hire.

## Assigned To
Tarun + Claude (process design session)

## Target Date
Before next developer hire

## Estimated Effort
3–4 hours (design session + document)

## Dependencies
- `programs/dt-transition/program.md` → H3 (Fellow Selection)
- `SSOTs/DT_SeedDeck_v10.md` → AIP identity (what we're hiring for)
- Blog: `blogs/2026-03-14-full-stack-builder-ego-problem.md` (the thinking is captured there)

## QA Criteria
- Process front-loads disqualification — wrong candidates exit at Stage 1 or 2, not Stage 3
- Assignment is genuinely cross-domain — cannot be answered by a pure coder
- Viva criteria are written so a V4 delegate can run it, not just Tarun
- Tarun has tested the process on at least one real candidate before marking done

## Fallback Plan
If process redesign is delayed: add a mandatory pre-viva brief (Stage 1 alone) as a minimum viable intervention. Costs almost nothing. Filters out the most obvious mismatches immediately.

---

## Status Log

| Date | Status | Note |
|---|---|---|
| 2026-03-14 | open | Created — surfaced from developer ego/viva pattern discussion |
