# Level 5: Evals

> **Testing outputs and catching regressions.**

LLM outputs are non-deterministic, so "it worked when I tried it" isn't testing. Evals are how production teams decide whether a prompt, model, or retrieval change made things better or worse, and how they catch regressions before users do.

**Prerequisites:** [Level 2](../02-first-llm-call/). Ideally you've built the Level 3 or Level 4 project, since you'll evaluate it here.
**Move on when:** you have an eval dataset, a mix of code-based and model-graded checks, and a way to fail a change automatically when quality drops.

[← Level 4: Agents and Tools](../04-agents-and-tools/) · [Back to the roadmap](../README.md) · Next: [Level 6: Guardrails and Governance →](../06-guardrails-and-governance/)

---

## Curated courses

### 1. [Evaluating AI Agents](https://www.deeplearning.ai/courses/evaluating-ai-agents)
- **Provider:** DeepLearning.AI (with Arize AI)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 2h 41m
- **One-line take:** The best single course on evaluating agents: it covers tracing, evaluating the router's choice of skill, convergence, and evaluating full agent trajectories.
- **Who should skip it:** People who only evaluate single-turn LLM calls. Course 2 or 4 is a better fit.

### 2. [Evaluating and Debugging Generative AI](https://www.deeplearning.ai/courses/evaluating-debugging-generative-ai)
- **Provider:** DeepLearning.AI (with Weights & Biases)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h
- **One-line take:** A compact introduction to tracing LLM pipelines and using model-based evaluation to find where things go wrong.
- **Who should skip it:** Learners who want to build evals from first principles in code. Course 4 goes deeper on writing them.

### 3. [Anthropic Prompt Evaluations](https://github.com/anthropics/courses/tree/master/prompt_evaluations)
- **Provider:** Anthropic
- **Free or Paid:** Free course materials (notebooks call the Claude API, which needs an API key and may cost money)
- **Hours:** ~4 hrs (est.)
- **One-line take:** Nine lessons that build up from human-graded evals to code-graded, classification, and model-graded evals with promptfoo. It's the most hands-on eval writing practice on this list.
- **Who should skip it:** People who prefer video over notebooks, or who need agent-specific evaluation (start with course 1).

### 4. [Automated Testing for LLMOps](https://www.deeplearning.ai/courses/automated-testing-llmops)
- **Provider:** DeepLearning.AI (with CircleCI)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 12m
- **One-line take:** Connects evals to CI/CD, covering automated tests, red-teaming checks, and deployment triggers, which is what turns evals into a regression gate.
- **Who should skip it:** People who haven't written any evals yet. Learn to write them first, then automate them.

### 5. [Evaluate AI Applications](https://academy.openai.com/public/courses/evaluate-ai-applications-pxds7)
- **Provider:** OpenAI Academy
- **Free or Paid:** Free (requires a free OpenAI Academy account to enroll)
- **Hours:** ~1h 10m
- **One-line take:** A current, practical course on building representative test cases, choosing evaluation approaches, diagnosing failures, and using results to prevent regressions.
- **Who should skip it:** Learners who want extensive code walkthroughs. It mixes lessons with one guided lab.

**Also worth a look:** [Arize: Ship Real Agents, Hands-On Evals for Agentic Applications](https://arize.com/docs/ax/learn/courses/ship-real-agents-hands-on-evals) (free workshop, ~2 hrs of video) walks through tracing, failure analysis, code and LLM-judge evals, and experiments on a financial analysis agent.

---

## Hands-on project: Eval Harness with a CI Regression Gate

**Problem statement:** You changed a prompt and it "seems better", but you can't prove it, and last week a change quietly broke answers for one type of question. Build an eval harness for one of your earlier projects (Level 2 extractor, Level 3 RAG assistant, or Level 4 agent) that scores changes and blocks regressions.

**Suggested stack:** Python with [`promptfoo`](https://github.com/promptfoo/promptfoo), [`deepeval`](https://github.com/confident-ai/deepeval), or your own pytest-based harness; GitHub Actions for CI. TypeScript alternative: promptfoo works natively with Node.

**Deliverables:**
- An eval dataset of 30+ cases in JSONL or CSV, including normal cases, edge cases, and a few adversarial inputs, each with expected behavior or a grading rubric.
- At least two grader types: deterministic code checks (schema valid, contains citation, correct enum) and an LLM-as-judge with a written rubric.
- A baseline report with scores per metric and per category.
- A comparison run between two versions (e.g. prompt v1 vs v2) showing what improved and what regressed.
- A CI workflow that runs the evals on every pull request and fails if the overall score drops more than an agreed threshold (e.g. 3 points) or any critical case fails.
- `EVAL_NOTES.md` on how you checked the LLM judge, e.g. by comparing its grades with your own on 10 cases.

**Done when:**
- [ ] Running the evals twice on the same version gives comparable results, and you've noted any variance.
- [ ] A deliberately broken prompt causes CI to fail.
- [ ] You can point to one regression the harness caught that you wouldn't have noticed by eyeballing.
