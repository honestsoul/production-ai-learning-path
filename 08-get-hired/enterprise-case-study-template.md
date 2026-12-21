# NDA-Safe Enterprise Case Study Template

Use this template to describe enterprise AI work that's covered by an NDA or confidentiality rules. It focuses on the problem, your decisions, and outcomes, without revealing confidential details.

> **Before you publish:** check your NDA, employment agreement, and company policy. If anything is unclear, ask your manager or legal team. Replace every bracketed placeholder, then run the final checklist at the bottom.

---

## Title
**[Generic system type] for [industry or function]**, e.g. "Governed RAG Assistant for Internal Policy Questions at a Large Financial Services Firm"

## 1. Context (2–3 sentences)
- Industry and organization type (no names): *e.g. "a large, regulated healthcare organization"*
- Team and your role: *e.g. "AI architect on a 6-person platform team"*
- Timeframe (optional, general): *e.g. "2025–2026"*

## 2. Problem
- What the business needed and why it mattered.
- Constraints: compliance or regulatory requirements, latency, scale, security review, legacy systems, budget. Describe them generally.

## 3. My role and responsibilities
- What **you** owned versus what the team owned. Be specific about your contribution.

## 4. Approach and architecture
- High-level design in generic terms: components such as ingestion, retrieval, orchestration, guardrails, evals, and observability.
- A **newly drawn** diagram using generic labels. Don't reuse internal diagrams.
- Technologies: list only publicly known tools and frameworks, not internal platforms with proprietary names.

## 5. Key decisions and trade-offs
| Decision | Options considered | Why this choice | Trade-off accepted |
|---|---|---|---|
| *e.g. Hybrid search vs vector-only* | | | |
| *e.g. Human approval for write actions* | | | |

## 6. Evaluation, guardrails, and governance
- How quality was measured (types of evals, not confidential datasets).
- Guardrails and controls applied (e.g. PII masking, injection defenses, access-controlled retrieval).
- How the system passed security or risk review, described generally.

## 7. Outcomes
- Results as ranges, relative changes, or qualitative outcomes, **only if not confidential**: *e.g. "reduced manual review effort significantly"*, *"improved answer groundedness in offline evals"*.
- What users or the business could do afterward that they couldn't before.

## 8. Lessons learned
- 2–4 lessons that show your judgment, including something you'd do differently.

## 9. Public analogue (optional)
- Link to a public portfolio project that demonstrates the same techniques on public or synthetic data.

---

## Final NDA-safety checklist

- [ ] No company, client, product, or internal system names.
- [ ] No source code, internal diagrams, screenshots, or data samples from work.
- [ ] No confidential numbers; metrics are generalized or omitted.
- [ ] No details that could identify the company when combined (rare domain + region + timeframe).
- [ ] No unreleased plans, vendor contract terms, or security findings.
- [ ] Diagrams were redrawn from scratch with generic labels.
- [ ] Checked against NDA, employment agreement, and company policy; approval obtained if required.
