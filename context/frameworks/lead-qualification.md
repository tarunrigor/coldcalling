# DT Frameworks — Lead Qualification (Frameworks 10, 16)

**General anti-hallucination rules that apply across ALL frameworks:**
1. If a framework has numbered assumptions (e.g., A146), never fabricate assumption numbers. Ask if unsure.
2. If a framework has a frozen question set, never add, remove, or reword questions without explicit instruction.
3. If a framework uses specific vocabulary (e.g., "Members" not "Employees"), use that vocabulary consistently.
4. Never fill in data you don't have. Say "not available" or "needs input" rather than inventing plausible values.
5. When in doubt about framework state (which version, which phase), ask. Don't assume the latest version.

---

## 10. ECP Screening Framework

### What It Is
The ECP (Early Company Profile) Light Screener — a Google Apps Script + Gemini pipeline that scores companies across lead qualification parameters with PROCEED/BORDERLINE/SKIP verdicts. Used for fast gate-checking before investing BD time.

### Structure (v4 — Current)

**4 API calls per company** (no separate scoring call — each research call self-scores). Gate verdict computed in code, not by LLM.

**Parameters:**

| Parameter | What It Measures | Data Source |
|---|---|---|
| P1: DM Accessibility | Can we reach a named human inside this company? | ZaubaCorp directors + LinkedIn/email search |
| P3: Promoter Skin in the Game | Family surnames on board + personal guarantees on loans | ZaubaCorp directors + active charges |
| P4: Growth Momentum | Revenue, EBITDA, networth trends over 2-3 years | Tofler financials |
| P5: Margin Health | EBITDA positive? Debt-to-revenue ratio? Credit rating? | Tofler + ZaubaCorp charges + CRISIL/ICRA |

**P2 (Founder Conviction)** was originally a separate parameter but was redesigned — conviction is measured through capability investments (new certifications, regulatory filings, facility upgrades, new product registrations), not public statements.

### Constraints — Do NOT:
- Try to identify "who runs the show" from public data. That's only knowable after first contact. P1 only asks: can we reach a named human?
- Score absence of data as negative for all parameters. For some (like P1), no LinkedIn = score lower. For others (like hiring data on Naukri), absence is neutral — MSMEs don't post on job boards.
- Hallucinate financial data for private Indian companies. Gemini grounding systematically fails to surface this data even when it's visible in Google search snippets. Flag when data is not found rather than inventing it.
- Assume "directors listed on ZaubaCorp = people running the company." In family businesses, the person listed may not be the decision-maker (e.g., UBL: Dr. Ratna Sudha listed, but Krishna runs operations; Kreative: Ravi runs the show since 2014).
- Use more than ~3500 tokens per company. The screener is designed for speed, not depth.

---

## 16. ICP Philosophy

### What It Is
DT's approach to identifying ideal client companies. This is epistemology, not just sales ops — it's a claim about what constitutes real evidence of company quality.

### Core Principles

1. **Manufacturing companies are preferred** because they have systems mental models, visible cost of inaction, and have accepted their current state is broken.

2. **Best targets are silent online.** Publicly visible data systematically undervalues the best MSME targets. Kreative Organics (₹100+ Cr) appears as a WATCH on public data but is a high-value active client.

3. **Two governing proxies:**
   - **Product/service hardness:** How few competitors can make what they make?
   - **Pitch audience:** Does the website speak to a technical decision-maker or a procurement buyer?

4. **Conviction is measured by capex, not words.** New certifications, regulatory filings, facility upgrades, DMF registrations = conviction. LinkedIn posts and thought leadership = noise.

### Constraints — Do NOT:
- Use social media activity as a qualification proxy. Silent companies are often the best targets.
- Use revenue-per-employee as a quality signal. Manufacturing companies have fundamentally different cost structures than tech companies.
- Apply US SaaS ICP frameworks to Indian MSMEs. Different data availability, different growth patterns, different decision cycles.
- Assume "visible online = quality company." The inverse is often true for MSMEs.
- Disqualify a company because public data looks thin. That might just mean they don't care about public visibility — which correlates with being heads-down on actual work.
