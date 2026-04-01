# UX Plan — DT Profile HTML/SVG
### Source: dt-profile-next100.md (markdown content locked)
### Design constraint: inherit PDGMS/Niyanta global CSS. No color/font decisions here.

---

## The Reader

**Primary:** ₹200-300Cr MD, R&D-driven, just had a 10-minute call with DT's BDR. Already interested. Not committed. Reading this on WhatsApp Web or laptop — sent as a link within 1 hour of the call.

**Secondary:** VP Ops, CFO, or board member the MD forwards it to. Has NOT had the call. Needs the document to work from cold.

**Reading context:** Busy. Will scan first, read second. If the scan does not hook, they will not read. The scan must deliver: what is this, why should I care, what do I do next.

---

## The Pacing Problem (from Ellis test)

The MD's emotional energy peaks at the end of "What Becomes Possible" — that is where he thinks "I want this." Then the markdown has 4 sections of detail (method, proof, team, operations) before the pilot and CTA. Energy dips. The HTML must solve this.

**Solution: two-act structure with a persistent CTA.**

---

## Act 1 — The Sell (above the fold + first scroll)

Everything the MD needs to decide "I want to learn more." Fast. Scannable. The primary reader recognises his situation. The secondary reader understands the proposition.

### Panel 1 — Hero (above the fold, no scroll)

- **Headline:** "Your R&D runs on hypothesis testing. Your business execution doesn't yet."
- **Subline:** "Scientific Execution — hypothesize, test, measure, iterate. The same method your R&D uses, applied to business."
- **One visual element:** Track 1 / Track 2 as two parallel lines. Track 1 is steady. Track 2 has gaps. No decoration — just the structural concept. SVG, not image. This is the only illustration in Act 1. The MD sees the two-track problem before reading a single paragraph.

### Panel 2 — The Two-Track Problem (first scroll)

- Short paragraphs. Same content as markdown Section 1.
- **"Count your Track 2 initiatives"** — this line gets visual weight. It is the moment the MD starts thinking about his own company. Slightly larger, or isolated in its own block. Not a heading — a provocation.
- The ₹1.5-2.5Cr line gets a callout treatment — not a box, but enough whitespace to make the number land.

### Panel 3 — The 5 Forces (second scroll)

- **NOT a numbered list.** The 5 forces are the scientific backbone of the document. They need to feel like a diagnostic framework, not a blog post.
- Each force gets its own card/block — name bold, description beneath. The MD scans the 5 names in 3 seconds and recognises 3 of them. Then he reads the ones that match his company.
- "95% of what looks like 'the team is not executing'..." — this line is the punchline. It sits AFTER the 5 cards, isolated, with whitespace above and below. The MD reads the 5 forces, then hits this line. That is the aha moment.
- "That is the gap Scientific Execution closes." — final line of the section. Connects diagnosis to method name.

### Panel 4 — What Becomes Possible (third scroll)

- Three bullet scenarios — each one a before/after pair. The "before" is what the MD lives with today. The "after" is what Scientific Execution produces. These should feel like a comparison — not side-by-side columns, but each bullet shows the contrast clearly (e.g., "8 months of 'we should do this' → 3 test iterations in 90 days").
- **₹300Cr vs ₹400Cr line** — the most important number in the document. Needs to land with weight. Whitespace. Size. Not buried in a paragraph.
- **Proof linkage line** — "Both were ₹200Cr+ R&D-driven companies." This line connects aspiration to evidence. It sits immediately after the ₹300Cr/₹400Cr line. The MD goes from "I want this" to "someone already did this" in one breath.

### Floating CTA — Always Visible

- From Panel 2 onward, a sticky/floating element at the bottom of the viewport. Not a popup. Not a banner. A quiet, persistent option.
- Content: "30-minute diagnosis — book a conversation with Tarun" + email/link.
- **Why:** The MD might decide at Panel 3 (after the 5 forces) that he wants to talk. He should not have to scroll to the bottom. The CTA is available whenever he is ready. If he is not ready, it does not interrupt — it sits at the bottom edge.
- This solves the pacing problem entirely. The MD can convert at the moment of peak energy (end of Act 1) WITHOUT skipping Act 2.

---

## Act 2 — The Proof (continued scrolling)

Everything the MD needs to believe it works and trust the people behind it. Slower pace. Denser content. The MD reads this section because Act 1 created the pull. The secondary reader (VP Ops, CFO) spends more time here than in Act 1.

### Panel 5 — What DT Does (the 5-step method)

- 5 steps as a vertical progression — each step builds on the previous one. Not cards (those were used for the 5 forces — different visual grammar for a different structure). The forces are diagnostic (what is wrong). The steps are procedural (what we do). They should FEEL different.
- Each step: name + one concrete example. The example does more work than the name. "Diagnose before acting" is a principle. "A pharma company thought it was a people problem. It was a handoff problem." is the proof that the principle works.
- The "starting problem" framing leads: "The toughest part is the start. After 2-3 iterations, your team runs it as routine." This is the reassurance — DT is not permanent. The system stays. DT exits.

### Panel 6 — Proof with Numbers

- Two proof stories, each as its own block.
- **Structure per story:** Company profile line (₹200Cr+, scientist founder, etc.) → Structural cause (what was actually wrong) → What DT did (specific actions) → Result (bold number: 3→1 day, ₹4Cr).
- The result number is the visual anchor. The MD sees "3 days → 1 day" and "₹4Cr in new revenue" before reading the narrative. If he is scanning, the numbers hook him into reading the story.
- **"We would rather earn that proof than claim it."** — this line ends the section. It is the honesty line. Sits with whitespace. It earns trust precisely because it admits a limitation.

### Panel 7 — The People

- Team section. Compact. Not full bios — the "In your company" lines are the primary content. The institutional credentials are secondary (smaller, or expandable).
- **UX logic:** The MD cares about what Tarun and GK will do IN HIS COMPANY. The credentials are for the secondary reader (CFO who needs to verify these are credible people). Design for both: "In your company" is visible. Full credentials are accessible but do not dominate.
- Consider: credentials as a collapsed/expandable section per person, or as a secondary line beneath the "In your company" block.

### Panel 8 — How It Works

- The Monday-to-Friday cycle. This should feel like a concrete operating rhythm, not a process diagram.
- Three lines: Monday (diagnosis), Tue-Thu (execution + unblocking), Friday (leadership view). Each one sentence. Clean.
- "Who runs this day-to-day depends on your company" — this line needs to be clear. It addresses the MD's unasked question: "am I hiring a person from DT?" The answer: maybe, maybe not. The method and platform stay regardless.
- "The person is not the system." — final line of this section. Isolate it.

---

## Act 3 — The Close (final scroll)

The MD has scanned Act 1, read some of Act 2, and arrives at the decision point. Or he clicked the floating CTA earlier and is already on a call. Either way, the close needs to work.

### Panel 9 — The Pilot

- "Let's get one initiative started" — action-oriented heading.
- Key numbers isolated: **90 days. 6-8 cycles. ₹5L.**
- Binary outcome: "Either the initiative moves to market, or you know exactly why it did not." This should feel like an experiment design — which it is.
- "That is how your R&D works. The pilot tests whether Scientific Execution can make your business initiatives work the same way." — hypothesis framing for the pilot itself.

### Panel 10 — The Emotional Close + CTA

- **"Your R&D built the products. Scientific Execution takes them to market."** — this line is the bridge between proof and emotion. Short. Prominent.
- **"You invested years in R&D to create real customer value. We invested 15 years in R&D to make business execution scientific. When both work together — your products reach market at the speed your R&D deserves."** — the peer recognition paragraph. This is the last thing the MD reads before the CTA.
- **CTA block:** "One conversation. Tarun will ask you about your Track 2 initiatives and walk you through which of the five structural forces applies to your situation. 30 minutes. No commitment. You will walk away with a diagnosis you can use — whether or not you work with DT."
- Contact: Tarun Ayitam — tarun@deepthought.education
- **The floating CTA disappears here** — the full CTA is now on screen. No duplication.

---

## SVG Elements (functional, not decorative)

Only 3 SVGs in the entire document. Each one communicates a structural concept faster than text.

| SVG | Where | What it shows | Why |
|---|---|---|---|
| **Track 1 / Track 2** | Panel 1 (hero) | Two parallel timelines. Track 1 is continuous. Track 2 has gaps/stalls. | The MD sees the two-track problem in 1 second. Sets up the entire document. |
| **5 Forces diagram** | Panel 3 | Five blocks arranged as forces acting on a central "new initiative." Not a cycle. Not a flow. Forces pressing inward. | The MD sees that these are structural pressures, not a checklist. The initiative is being squeezed by the system around it. |
| **5-Step method** | Panel 5 | Vertical progression: Diagnose → Design → Test → Measure → Iterate, with a loop arrow from Iterate back to Measure (or Test). | Shows that this is a cycle, not a linear process. The iteration is the point. Contrasts with the 5 forces (which are static pressures) — the method is dynamic. |

**No other illustrations.** No stock imagery. No icons for section headers. No decorative elements. The SVGs earn their space by communicating structure. Everything else is typography and whitespace.

---

## Scroll Behavior

- **Single continuous scroll.** No tabs, no accordion sections for main content, no "click to read more" for Act 1 or Act 2. The document is meant to be read as a narrative. Breaking it into tabs breaks the argument chain.
- **Exception:** Team credentials can be expandable (Panel 7) because the primary reader does not need them and the secondary reader does.
- **Scroll depth marker (optional):** A subtle progress indicator showing which act the reader is in. Not numbered — just a visual position. Helps the MD know "I am halfway through" without counting sections.

---

## Mobile Considerations

The document will be opened from WhatsApp on mobile first. Then possibly reopened on laptop.

- Panel 1 (hero) must work on a phone screen. Headline + subline + Track 1/Track 2 SVG must fit above the fold on mobile.
- The floating CTA must not cover content on mobile. Position: bottom of viewport, thin bar, one line of text + one action (email link or calendar link).
- The 5 forces cards should stack vertically on mobile. No horizontal scroll.
- ₹300Cr vs ₹400Cr number must be visible on mobile without being in a paragraph — it needs its own line/block.

---

## What This Plan Does NOT Decide

- Colors, fonts, spacing values — inherited from PDGMS/Niyanta CSS
- Specific SVG style (line weight, fill, animation) — decided during implementation
- Hosting / URL structure — decided with tech team
- Analytics / tracking — decided separately
- Whether to use a calendar link (Calendly, Cal.com) or just email — decided by Tarun

---

*Content source: `programs/coldcalling-dt/outputs/dt-profile-next100.md`*
*This plan is the UX specification. The markdown is the content specification. Together they define the deliverable.*
