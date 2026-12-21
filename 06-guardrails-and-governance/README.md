# Level 6: Guardrails and Governance

> **Input and output guardrails, PII and secrets, prompt injection, safety testing, and governance.**

This is the level where prototypes either become production systems or get stuck in security review. Guardrails are the technical controls that keep inputs and outputs safe. Governance is how an organization decides what the system may do, who is accountable, and what evidence is needed before launch. You need both.

**Prerequisites:** [Level 4](../04-agents-and-tools/) and [Level 5](../05-evals/). Guardrails need to be tested like any other behavior, so evals come first.
**Move on when:** you can design layered defenses for an LLM or agent system, test them with adversarial cases, map controls to OWASP and NIST, and produce a sign-off pack a security or risk reviewer would accept.

[← Level 5: Evals](../05-evals/) · [Back to the roadmap](../README.md) · Next: [Level 7: Deploy and Observe →](../07-deploy-and-observe/)

---

## Curated courses

### 1. [Safe and Reliable AI via Guardrails](https://www.deeplearning.ai/courses/safe-and-reliable-ai-via-guardrails)
- **Provider:** DeepLearning.AI (with Guardrails AI)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 42m
- **One-line take:** The most direct introduction to guardrails as code: validating structure, detecting PII leakage, and checking outputs against rules before they reach users.
- **Who should skip it:** People looking for governance and policy frameworks. This is hands-on and technical.

### 2. [Red Teaming LLM Applications](https://www.deeplearning.ai/courses/red-teaming-llm-applications)
- **Provider:** DeepLearning.AI (with Giskard)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 39m
- **One-line take:** Teaches you to attack your own application before someone else does, covering vulnerabilities like prompt injection, hallucination, and harmful content, plus automated scanning.
- **Who should skip it:** Anyone without a working LLM app to test. Build one in Levels 2–4 first.

### 3. [Quality and Safety for LLM Applications](https://www.deeplearning.ai/courses/quality-safety-llm-applications)
- **Provider:** DeepLearning.AI (with Microsoft)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 2h 16m
- **One-line take:** Connects evaluation to safety, covering how to measure quality and then add safeguards, which is how guardrails get tested rather than just installed.
- **Who should skip it:** Learners who've completed Level 5 and course 1 here. Some of the evaluation material will overlap.

### 4. [Governing AI Agents](https://www.deeplearning.ai/courses/governing-ai-agents)
- **Provider:** DeepLearning.AI (with Cisco)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 30m
- **One-line take:** One of the few free courses focused specifically on governing *agents*: what they can access, what they're allowed to do, and how to keep them accountable.
- **Who should skip it:** People building simple single-turn chatbots with no tools or actions.

### 5. [Implement Security for AI](https://learn.microsoft.com/en-us/training/paths/implement-ai-security/)
- **Provider:** Microsoft Learn
- **Free or Paid:** Free
- **Hours:** 3h 59m
- **One-line take:** The enterprise view: defense-in-depth for AI workloads, data security posture, securing agent identities, and analyzing AI identity risks, which is what security teams actually review.
- **Who should skip it:** People outside the Microsoft ecosystem who want vendor-neutral concepts. It's framed around Microsoft's security products.

---

## Go deeper: frameworks, references, and tools

These aren't courses, but they're the references reviewers and security teams use. Read them alongside the courses.

| Resource | Type | Why it matters |
|---|---|---|
| [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/) | Framework | The common vocabulary for LLM risks, from prompt injection (LLM01) to unbounded consumption (LLM10). |
| [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | Framework | Extends the LLM risks to agents that plan, use tools, and act autonomously. |
| [OWASP Agentic AI: Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/) | Reference | A threat model for agentic systems with mitigations. |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Framework | The Govern, Map, Measure, Manage functions used to structure AI governance. |
| [NIST AI 600-1: Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) | Framework | Applies the AI RMF to generative AI risks. |
| [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) | Reference | Protocol-level risks and mitigations for MCP servers and clients. |
| [Guardrails AI](https://github.com/guardrails-ai/guardrails) | Tool (Python) | Validators for LLM inputs and outputs. |
| [NVIDIA NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | Tool (Python) | Programmable rails for conversational flows, including topical and safety rails. |
| [Microsoft PyRIT](https://github.com/microsoft/PyRIT) | Tool (Python) | Open-source framework for automated red teaming of generative AI systems. |

---

## The production mindset: defense in depth

No single guardrail is enough. Production systems layer controls so that if one fails, another still catches the problem:

1. **Before the model:** authenticate the user, validate and normalize input, detect injection attempts, and filter or mask PII and secrets.
2. **Around the model:** a hardened system prompt that separates instructions from data, least-privilege context (only retrieve what the user is allowed to see), and limits on tokens and requests.
3. **At the tool boundary:** allow-listed tools, schema-validated arguments, authorization checks using the *user's* permissions, and human approval for high-impact actions.
4. **After the model:** output validation (schema, policy, groundedness), PII and secret leak detection, and safe rendering so model output is never executed as code or HTML.
5. **Across everything:** logging and tracing, evals that include adversarial cases, monitoring and alerts, and an incident response plan.

➡️ Use the **[Production Guardrails Checklist](./production-guardrails-checklist.md)** to apply this to your own system and prepare a pre-production sign-off.

---

## Hands-on project: Guarded Enterprise Assistant + Governance Review Pack

**Problem statement:** A company wants an internal assistant that answers employee questions from HR and IT documents and can open IT tickets. Security and risk teams won't approve it until they see how it handles prompt injection, PII, unauthorized data access, and unsafe actions. Build the guarded assistant **and** the review pack that gets it approved.

**Suggested stack:** Python, an LLM API, your Level 3 RAG pipeline or Level 4 MCP agent as the base, a guardrails library ([Guardrails AI](https://github.com/guardrails-ai/guardrails) or [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)), a PII detection library such as [Microsoft Presidio](https://github.com/microsoft/presidio), and your Level 5 eval harness.

**Deliverables:**

*Part A: The guarded assistant*
- **Input guardrails:** length limits, injection and jailbreak detection, and PII masking before the prompt reaches the model.
- **Access control in retrieval:** documents tagged by role (e.g. employee, HR, IT admin), with retrieval filtered by the user's role.
- **Tool boundary:** the ticket tool validates arguments, runs with the user's identity, and requires confirmation before creating a ticket.
- **Output guardrails:** schema or policy checks, PII and secret leak detection, a groundedness check against retrieved sources, and safe fallback responses when a check fails.
- **Audit logging:** every request records the user role, guardrail decisions, retrieved document IDs, tool calls, and final outcome, without storing raw PII.

*Part B: The governance review pack*
- **Threat model** listing assets, entry points, and abuse cases (at least 8), each mapped to OWASP LLM Top 10 or Agentic Top 10 IDs.
- **Risk register** with likelihood, impact, mitigation, owner, and residual risk for each risk.
- **Adversarial test suite** of 25+ cases: direct and indirect prompt injection (including instructions hidden in documents), PII extraction attempts, cross-role data access, jailbreaks, and tool misuse.
- **Evaluation report** comparing guardrail pass/fail rates before and after your defenses, using your Level 5 harness.
- **Completed [Production Guardrails Checklist](./production-guardrails-checklist.md)** with evidence links for each item.
- **Sign-off summary** (one page) stating what the system does, what it must never do, residual risks, monitoring plan, and rollback plan.

**Done when:**
- [ ] The adversarial suite runs automatically, and you can show the block or safe-response rate for each attack category.
- [ ] A user without the HR role can never retrieve HR-only content, even through prompt injection.
- [ ] Indirect prompt injection inside a retrieved document cannot trigger the ticket tool.
- [ ] Audit logs let you reconstruct any request without exposing raw PII.
- [ ] A reviewer who has never seen your code could decide whether to approve it using only the review pack.
