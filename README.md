# Production AI Learning Path

![Production AI Learning Path](./assets/production-ai-path-banner.png)

**A practitioner's roadmap for engineers, architects, and career switchers who want to build, evaluate, secure, and ship LLM and agent systems that survive production.**

📬 [Subscribe to Applied Stack](https://appliedstack.ai/) · ⚡ [Production AI Bootcamp & Lightning Lessons](https://maven.com/brij/production-ai-bootcamp)

---

## Why this repo exists

Most "free AI courses" lists are long, unordered, and full of dead links. This one is different:

- **Ordered by the path you'd actually follow in production**, from your first Python script to governance sign-off and the job interview.
- **Five strong picks per level**, not fifty. Each pick says what it's good for and **who should skip it**.
- **One hands-on project per level**, so you finish each stage with something you can show.
- **Guardrails and governance get the deepest treatment**, because that's where production AI projects most often stall.

## The roadmap

| Level | Focus | You'll be able to | Project |
|---|---|---|---|
| [1. Start Here](./01-start-here/) | Python, APIs, and setup for people coming from other roles | Write Python, call an API, and manage keys and environments safely | CLI that calls a public API |
| [2. First LLM Call](./02-first-llm-call/) | Prompting and structured output | Write reliable prompts and get validated JSON back | Structured ticket extractor |
| [3. RAG](./03-rag/) | Embeddings, vector search, hybrid search | Build retrieval that finds the right evidence and cites it | Hybrid-search docs assistant |
| [4. Agents, Tools, and Harness](./04-agents-and-tools/) | Tool calling, MCP, agent harness, multi-step agents | Give a model tools, expose them over MCP, and wrap multi-step loops in a reliable harness | MCP server + harnessed tool-calling agent |
| [5. Evals](./05-evals/) | Testing outputs and catching regressions | Build eval sets, judges, and regression gates | Eval harness with CI gate |
| [6. Guardrails and Governance](./06-guardrails-and-governance/) | Input/output guardrails, PII, prompt injection, governance | Design layered defenses and produce a pre-production sign-off | Guarded assistant + governance review pack |
| [7. Deploy and Observe](./07-deploy-and-observe/) | Cost, tracing, monitoring in production | Ship a service with tracing, cost tracking, and alerts | Traced, cost-aware API service |
| [8. Get Hired](./08-get-hired/) | Portfolio projects and showing enterprise work you can't share publicly | Present your work, including NDA-covered work, convincingly | Portfolio + NDA-safe case study |

### How to use it

1. Start at the lowest level where you'd struggle to explain the concepts to a colleague.
2. Pick **one or two** courses per level, not all five. Use "Who should skip it" to choose.
3. Do the level project before moving on. The projects build on each other and become your Level 8 portfolio.
4. Don't skip Level 5 or Level 6. A demo that can't be evaluated or governed isn't production-ready.

### How each course entry is structured

Every course lists its **provider**, whether it's **free or paid**, **hours**, a **one-line take**, and **who should skip it**. Hours come from the provider's page when it lists them. When it doesn't, the entry is marked `~X hrs (est.)`. Prices and access can change, so check the course page.

## New This Month (December 2026)

Launch edition. These are the picks worth your time this month:

- 🆕 **Launch: all 8 levels are live**, each with 5 curated courses and a hands-on project.
- 🛡️ **[Production Guardrails Checklist](./06-guardrails-and-governance/production-guardrails-checklist.md)** (Level 6): input and output guardrails, PII and secrets filtering, prompt-injection defenses, OWASP LLM Top 10 / NIST AI RMF mapping, and pre-production sign-off criteria.
- 🧭 **[Hugging Face Context Course](https://huggingface.co/learn/context-course/unit0/introduction)** (Level 4): a newer free course on skills, MCP, plugins, subagents, and hooks, which are the building blocks of context engineering.
- 📊 **[Arize AX: How to Observe, Evaluate, and Improve AI Agents](https://courses.arize.com/l/pdp/arize-ax-getting-started-how-to-observe-evaluate-debug-and-improve-ai-agents)** (Level 7): a free 13-episode series that goes from tracing to production monitors and alerts.
- 🔒 **[NDA-Safe Enterprise Case Study Template](./08-get-hired/enterprise-case-study-template.md)** (Level 8): a way to show enterprise work you can't share publicly.

*Updated monthly. Suggest an addition via [CONTRIBUTING.md](./CONTRIBUTING.md).*

## Contributing

Found a great free course or spotted a dead link? Contributions are welcome. Read [CONTRIBUTING.md](./CONTRIBUTING.md) or use the ["Suggest a resource" issue template](.github/ISSUE_TEMPLATE/suggest-resource.md).

## License

[MIT](./LICENSE). Course materials linked here belong to their respective providers.
