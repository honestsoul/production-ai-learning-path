# Level 7: Deploy and Observe

> **Cost, tracing, monitoring in production.**

A working notebook isn't a production system. Once real users arrive, you need to know what each request did (tracing), whether quality is holding (monitoring and online evals), what it costs (cost tracking), and how to roll back when something breaks.

**Prerequisites:** [Level 5](../05-evals/) and [Level 6](../06-guardrails-and-governance/).
**Move on when:** you can deploy an LLM service, trace each request end to end, track cost and latency per request, and get alerted when quality, errors, or spend drift.

[← Level 6: Guardrails and Governance](../06-guardrails-and-governance/) · [Back to the roadmap](../README.md) · Next: [Level 8: Get Hired →](../08-get-hired/)

---

## Curated courses

### 1. [LLMOps](https://www.deeplearning.ai/courses/llmops)
- **Provider:** DeepLearning.AI (with Google Cloud)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 31m
- **One-line take:** A clear overview of the LLMOps lifecycle, from data and prompt management to deployment and monitoring, that gives you the map before you pick tools.
- **Who should skip it:** Engineers who've already operated ML systems in production and want hands-on tracing. Start with course 2.

### 2. [Arize AX: How to Observe, Evaluate, and Improve AI Agents](https://courses.arize.com/l/pdp/arize-ax-getting-started-how-to-observe-evaluate-debug-and-improve-ai-agents)
- **Provider:** Arize AI (Arize University)
- **Free or Paid:** Free
- **Hours:** ~2 hrs (est.; 13 episodes totaling about 1h 20m of video, plus hands-on steps)
- **One-line take:** Follows one real agent from "works on my test queries" to production: OpenTelemetry tracing, evals, judge calibration, experiments, monitoring live traffic, and alerts.
- **Who should skip it:** People who don't want to use Arize's tooling. The concepts still transfer, but the demos use Arize AX.

### 3. [Optimize AI Application Performance](https://academy.openai.com/public/courses/optimize-ai-application-performance-1k50h)
- **Provider:** OpenAI Academy
- **Free or Paid:** Free (requires a free OpenAI Academy account to enroll)
- **Hours:** ~45 min
- **One-line take:** Short and practical on using production evidence to compare versions and make deliberate trade-offs between quality, latency, throughput, reliability, and cost.
- **Who should skip it:** Learners who need implementation detail. It's a decision-making course, not a build-along.

### 4. [Semantic Caching for AI Agents](https://www.deeplearning.ai/courses/semantic-caching-for-ai-agents)
- **Provider:** DeepLearning.AI (with Redis)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 24m
- **One-line take:** A concrete cost and latency lever: cache semantically similar requests so repeated questions don't hit the model every time.
- **Who should skip it:** Anyone whose traffic has little repetition, or who hasn't deployed anything yet.

### 5. [Monitor, Evaluate, and Operate Multi-Agent AI Solutions in Azure](https://learn.microsoft.com/en-us/training/paths/aaai-4-monitor-evaluate-operate-multi-agent-ai-solutions-azure/)
- **Provider:** Microsoft Learn
- **Free or Paid:** Free
- **Hours:** 3h 23m
- **One-line take:** The operations view for production agent systems: observability, evaluation experiments, cost control, and incident response, framed for enterprise teams.
- **Who should skip it:** Beginners and people outside Azure. It's an advanced path that assumes production experience.

**Also worth a look:** [Operationalize Generative AI Applications (GenAIOps)](https://learn.microsoft.com/en-us/training/paths/operationalize-gen-ai-apps/) (Microsoft Learn, free, 7h 37m) covers the full lifecycle including automated testing, monitoring, and tracing. [Efficiently Serving LLMs](https://www.deeplearning.ai/courses/efficiently-serving-llms) (DeepLearning.AI, free, 1h 33m) is useful if you self-host open models.

---

## Hands-on project: Traced, Cost-Aware AI Service

**Problem statement:** Your Level 6 guarded assistant works locally, but nobody can tell what it costs, how slow it is, or when quality drops. Turn it into a deployed service with tracing, cost tracking, and alerts.

**Suggested stack:** Python with FastAPI (or TypeScript with Node.js), Docker, OpenTelemetry instrumentation, an observability backend such as [Arize Phoenix](https://github.com/Arize-ai/phoenix) or another OpenTelemetry-compatible tool, your Level 5 eval harness, and any hosting option you're comfortable with (a free tier is fine).

**Deliverables:**
- A containerized API (`Dockerfile`, `docker-compose.yml` optional) exposing your assistant, with configuration through environment variables.
- Tracing for every request: spans for guardrails, retrieval, model calls, and tool calls, including token counts.
- Cost tracking: per-request estimated cost from token usage and model pricing, aggregated per day and per user or tenant.
- A small load test (e.g. 100 requests) with p50/p95 latency reported.
- A monitoring dashboard or report covering request volume, error rate, latency, cost, guardrail block rate, and an online quality signal (e.g. sampled evals or user feedback).
- At least two alert rules, e.g. error rate above a threshold and daily cost above a budget, plus a short runbook for each.
- `DEPLOYMENT.md` with deploy, rollback, and incident steps, including a cost optimization you tried (caching, smaller model for easy queries, or prompt trimming) and its measured effect.

**Done when:**
- [ ] You can open any request's trace and see each step, its latency, and its token usage.
- [ ] You can state the cost of 1,000 requests and show the before/after of one optimization.
- [ ] A simulated failure (e.g. provider timeout) triggers your error handling and shows up in monitoring.
- [ ] You can roll back to the previous version by following only `DEPLOYMENT.md`.
