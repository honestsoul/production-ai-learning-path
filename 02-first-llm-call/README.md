# Level 2: First LLM Call

> **Prompting and structured output.**

Once you can call an API, the next step is calling a model and getting back something your software can rely on. This level covers prompt design, and then the production skill that matters more: **structured output** validated against a schema, so downstream code doesn't break when the model phrases things differently.

**Prerequisites:** [Level 1](../01-start-here/): basic Python and calling an API.
**Move on when:** you can write a prompt with a clear role, instructions, and examples, and reliably get JSON back that passes schema validation.

[← Level 1: Start Here](../01-start-here/) · [Back to the roadmap](../README.md) · Next: [Level 3: RAG →](../03-rag/)

---

## Curated courses

### 1. [ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng)
- **Provider:** DeepLearning.AI (with OpenAI)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 40m
- **One-line take:** Still the best short introduction to prompting *for developers*: it frames prompts as instructions to a system you're building, not magic words for a chatbot.
- **Who should skip it:** People who've already built prompt-based features. It covers fundamentals only and doesn't go into structured output.

### 2. [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- **Provider:** Anthropic
- **Free or Paid:** Free course materials (exercises call the Claude API, which needs an API key and may cost money)
- **Hours:** ~5 hrs (est.)
- **One-line take:** Nine chapters of hands-on exercises with an answer key. Separating instructions from data, using XML-style tags, and few-shot examples are habits that carry straight into production prompts.
- **Who should skip it:** People who only want video lectures. This is notebook-based and expects you to do the exercises.

### 3. [Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output)
- **Provider:** DeepLearning.AI
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 21m
- **One-line take:** A focused tour of getting dependable structured data out of models, which is the bridge between a chat demo and software that can act on the result.
- **Who should skip it:** Anyone who hasn't made an LLM API call yet. Take course 1 or 2 first.

### 4. [Pydantic for LLM Workflows](https://www.deeplearning.ai/courses/pydantic-for-llm-workflows)
- **Provider:** DeepLearning.AI
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 50m
- **One-line take:** Shows how schema validation with Pydantic turns "the model usually returns JSON" into "the output is valid or we retry", which is how production pipelines stay reliable.
- **Who should skip it:** TypeScript-only developers (the ideas transfer, but the code is Python) and people who already use Pydantic models for LLM outputs daily.

### 5. [Anthropic Real World Prompting](https://github.com/anthropics/courses/tree/master/real_world_prompting)
- **Provider:** Anthropic
- **Free or Paid:** Free course materials (notebooks call the Claude API, which needs an API key and may cost money)
- **Hours:** ~3 hrs (est.)
- **One-line take:** Walks through complex, realistic prompts such as a medical prompt, a call summarizer, and a customer support bot, and shows the iterative process behind them.
- **Who should skip it:** Beginners who haven't done the interactive tutorial (course 2). Anthropic recommends finishing that one first.

---

## Hands-on project: Support Ticket Structured Extractor

**Problem statement:** Support teams get free-text tickets and need clean fields for routing: category, priority, product, and a summary. Build a small program that turns raw ticket text into validated structured data.

**Suggested stack:** Python, an LLM API of your choice (OpenAI, Anthropic, or another provider), `pydantic` for schemas, `python-dotenv` for keys. TypeScript alternative: Node.js with `zod`.

**Deliverables:**
- A schema (e.g. `TicketExtraction`) with typed fields, enums for category and priority, and field descriptions.
- A script that reads a JSONL file of 20+ sample tickets (you can write them yourself) and writes validated JSON output.
- Validation failure handling: on invalid output, retry once with the error message fed back to the model, then record the failure.
- A short `RESULTS.md` reporting how many tickets validated on the first try versus after retry, and notes on the failures.
- Two or three prompt versions saved in the repo, showing how the prompt evolved.

**Done when:**
- [ ] Every output row either matches the schema or is explicitly logged as a failure. Nothing silently malformed gets through.
- [ ] Re-running on the same input produces the same field types and enum values.
- [ ] `RESULTS.md` explains at least one failure and what prompt or schema change fixed it.
