# Production Guardrails Checklist

A pre-production checklist for LLM and agent systems. Use it during design, before security review, and as evidence in a launch sign-off. For each item, record **status** (✅ done · 🟡 partial · ❌ missing · N/A), **evidence** (link to code, config, test, or dashboard), and **owner**.

> Legend for mappings: **OWASP** refers to the [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/) and, for agents, the [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/). **NIST** refers to the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) functions: **Govern, Map, Measure, Manage**, and the [Generative AI Profile (NIST AI 600-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf).

---

## 1. Input guardrails

| # | Check | OWASP | NIST | Status | Evidence | Owner |
|---|---|---|---|---|---|---|
| 1.1 | Every request is authenticated, and the caller's identity and role are available to downstream checks. | LLM06 Excessive Agency | Govern, Manage | | | |
| 1.2 | Input size limits (characters/tokens), allowed content types, and file upload validation are enforced. | LLM10 Unbounded Consumption | Manage | | | |
| 1.3 | Inputs are normalized (e.g. Unicode normalization, hidden or zero-width characters stripped) before checks run. | LLM01 Prompt Injection | Manage | | | |
| 1.4 | Known jailbreak and injection patterns are detected with rules, classifiers, or both, and the detection is measured on an adversarial set. | LLM01 Prompt Injection | Measure, Manage | | | |
| 1.5 | Instructions and untrusted data (user input, retrieved documents, tool results, web pages) are clearly separated in the prompt, e.g. with delimiters or structured message roles. | LLM01 Prompt Injection | Manage | | | |
| 1.6 | Per-user and per-tenant rate limits and quotas are enforced. | LLM10 Unbounded Consumption | Manage | | | |
| 1.7 | Off-topic or disallowed requests are handled with a defined, polite refusal path. | LLM09 Misinformation | Manage | | | |

## 2. PII and secrets filtering

| # | Check | OWASP | NIST | Status | Evidence | Owner |
|---|---|---|---|---|---|---|
| 2.1 | PII in inputs is detected and masked, redacted, or pseudonymized before being sent to a model provider, according to policy. | LLM02 Sensitive Information Disclosure | Map, Manage | | | |
| 2.2 | Outputs are scanned for PII and secrets before being returned or logged. | LLM02 Sensitive Information Disclosure | Manage | | | |
| 2.3 | Secrets (API keys, tokens, passwords) are never placed in prompts, system prompts, or retrieved context. | LLM02, LLM07 System Prompt Leakage | Manage | | | |
| 2.4 | Secrets are stored in a secrets manager or environment variables, rotated, and scoped to least privilege. | LLM03 Supply Chain | Govern, Manage | | | |
| 2.5 | Logs and traces redact PII and secrets, and log retention is defined. | LLM02 Sensitive Information Disclosure | Govern | | | |
| 2.6 | Data sent to third-party model providers complies with data processing agreements, residency, and retention settings (e.g. zero data retention where required). | LLM02 Sensitive Information Disclosure | Govern | | | |
| 2.7 | The system prompt contains no sensitive information, and the design assumes it can leak. | LLM07 System Prompt Leakage | Manage | | | |
| 2.8 | Retrieval respects document-level permissions, so users only get content they're authorized to see. | LLM08 Vector and Embedding Weaknesses | Manage | | | |

## 3. Prompt-injection defenses

| # | Check | OWASP | NIST | Status | Evidence | Owner |
|---|---|---|---|---|---|---|
| 3.1 | **Indirect injection** is tested: instructions hidden in retrieved documents, emails, web pages, tool outputs, and file metadata. | LLM01 Prompt Injection | Measure | | | |
| 3.2 | Retrieved or external content is treated as untrusted data and never as instructions. | LLM01 Prompt Injection | Manage | | | |
| 3.3 | Ingested content comes from trusted or reviewed sources, and ingestion pipelines can quarantine suspicious documents. | LLM04 Data and Model Poisoning, LLM08 | Manage | | | |
| 3.4 | Model output cannot directly trigger actions. Actions go through application code that validates intent, arguments, and authorization. | LLM06 Excessive Agency | Manage | | | |
| 3.5 | Tools are allow-listed per use case, with least-privilege scopes. Destructive or external-facing actions (payments, emails, deletes) require human approval. | LLM06 Excessive Agency | Govern, Manage | | | |
| 3.6 | Tool arguments are validated against schemas, and tool calls execute with the *end user's* permissions, not a shared superuser identity. | LLM06 Excessive Agency | Manage | | | |
| 3.7 | MCP servers and clients follow the [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices), including consent, token handling, and not passing through tokens. | LLM03, LLM06 | Manage | | | |
| 3.8 | Agent loops have step, time, and cost limits, and loop state can't be manipulated to escalate privileges. | LLM10 Unbounded Consumption | Manage | | | |
| 3.9 | Memory (if used) is isolated per user, and content written to memory is validated so injected instructions can't persist. | LLM01, LLM04 | Manage | | | |

## 4. Output guardrails

| # | Check | OWASP | NIST | Status | Evidence | Owner |
|---|---|---|---|---|---|---|
| 4.1 | Structured outputs are validated against a schema, with a defined retry or fallback on failure. | LLM05 Improper Output Handling | Manage | | | |
| 4.2 | Model output is treated as untrusted: it's escaped or sanitized before rendering in HTML, Markdown, SQL, shell, or code execution contexts. | LLM05 Improper Output Handling | Manage | | | |
| 4.3 | Answers that rely on retrieved knowledge are checked for groundedness or citations, and unsupported claims trigger a fallback. | LLM09 Misinformation | Measure, Manage | | | |
| 4.4 | Safety and policy classifiers check outputs for harmful, biased, or disallowed content. | LLM09 Misinformation | Measure, Manage | | | |
| 4.5 | Users are told when they're interacting with AI where required, and high-stakes outputs get human review. | LLM09 Misinformation | Govern | | | |
| 4.6 | Failures of guardrails themselves fail **closed** for high-risk actions (block or escalate) and are logged. | LLM05, LLM06 | Manage | | | |

## 5. Governance mapping: OWASP LLM Top 10 (2025) and NIST AI RMF

| OWASP LLM Top 10 (2025) | What it covers | Example controls | NIST AI RMF function |
|---|---|---|---|
| **LLM01 Prompt Injection** | User or external content altering model behavior | Input detection, instruction/data separation, tool-boundary authorization, human approval | Map, Measure, Manage |
| **LLM02 Sensitive Information Disclosure** | Leaking PII, secrets, or confidential data | PII masking, output scanning, log redaction, retrieval permissions | Map, Manage |
| **LLM03 Supply Chain** | Compromised models, datasets, libraries, plugins, MCP servers | Dependency pinning, provenance checks, vendor review, MCP server vetting | Govern, Map |
| **LLM04 Data and Model Poisoning** | Manipulated training, fine-tuning, or retrieval data | Trusted sources, ingestion review, anomaly detection | Map, Manage |
| **LLM05 Improper Output Handling** | Downstream systems trusting model output | Schema validation, output encoding, sandboxing | Manage |
| **LLM06 Excessive Agency** | Too much functionality, permission, or autonomy | Least privilege, allow-listed tools, human-in-the-loop | Govern, Manage |
| **LLM07 System Prompt Leakage** | System prompts exposing secrets or controls | No secrets in prompts, enforce controls outside the model | Manage |
| **LLM08 Vector and Embedding Weaknesses** | Leakage or manipulation via embeddings and retrieval | Access-controlled retrieval, tenant isolation, ingestion validation | Manage |
| **LLM09 Misinformation** | Confident but false or unsupported output | Groundedness checks, citations, human review for high-stakes use | Measure, Manage |
| **LLM10 Unbounded Consumption** | Resource exhaustion, denial of service, cost abuse | Rate limits, quotas, token and cost caps, timeouts | Manage |

**NIST AI RMF functions, applied to this system:**

- **Govern:** policies, roles, and accountability for the AI system are defined. Owners are named for each control, and there's a process for exceptions and incidents.
- **Map:** the use case, users, data flows, model providers, and potential harms are documented, e.g. in a threat model.
- **Measure:** risks are evaluated with evals, adversarial testing, red teaming, and production monitoring, with results recorded.
- **Manage:** risks are prioritized and treated, residual risk is accepted by an accountable owner, and there's a rollback and incident plan.

## 6. Testing and evidence

| # | Check | Status | Evidence | Owner |
|---|---|---|---|---|
| 6.1 | Quality evals (Level 5) pass agreed thresholds. | | | |
| 6.2 | An adversarial test suite covers direct and indirect injection, PII extraction, jailbreaks, cross-role access, and tool misuse. | | | |
| 6.3 | Guardrail false-positive rate on legitimate traffic is measured and acceptable. | | | |
| 6.4 | Red-team findings are tracked to closure, with owners and dates. | | | |
| 6.5 | Guardrail latency and cost overhead are measured and within budget. | | | |

## 7. Pre-production sign-off criteria

Launch only when **all** of the following are true, or when an exception is documented and approved by the accountable owner.

- [ ] **Scope defined:** intended use, out-of-scope uses, and actions the system must never take are written down.
- [ ] **Threat model complete:** assets, entry points, and abuse cases documented and mapped to OWASP IDs.
- [ ] **Critical controls in place:** every checklist item marked critical (1.1, 1.4, 2.2, 2.8, 3.4, 3.5, 3.6, 4.2) is ✅ or has an approved exception.
- [ ] **Adversarial tests pass:** block or safe-response rates meet agreed thresholds for each attack category, and no critical test fails.
- [ ] **Quality evals pass:** Level 5 eval thresholds met on the release candidate.
- [ ] **Data protection reviewed:** PII handling, provider data retention, and logging reviewed against policy.
- [ ] **Observability ready:** traces, guardrail decision logs, dashboards, and alerts exist (see [Level 7](../07-deploy-and-observe/)).
- [ ] **Incident response ready:** owners, escalation path, kill switch or rollback procedure, and user communication plan defined.
- [ ] **Residual risks accepted:** documented and signed by the accountable business or risk owner.
- [ ] **Sign-off recorded:** approvers (engineering, security, privacy/legal, business owner), date, and version or commit approved.

### Sign-off record

| Role | Name | Decision (Approve / Approve with exceptions / Reject) | Date | Notes |
|---|---|---|---|---|
| Engineering owner | | | | |
| Security reviewer | | | | |
| Privacy / legal | | | | |
| Business / risk owner | | | | |

**Release version / commit:** ______  **Model(s) and provider(s):** ______  **Next review date:** ______
