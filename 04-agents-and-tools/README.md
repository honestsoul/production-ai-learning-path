# Level 4: Agents, Tools, and Harness

> **Tool calling, MCP, agent harness, and multi-step agents.**

An agent is an LLM that can call tools and decide what to do next. In production, the questions become: which tools should it have, how do you expose them safely (MCP), how do you keep multi-step loops from wandering, and where does a human approve an action?

**Prerequisites:** [Level 2](../02-first-llm-call/) structured output. [Level 3](../03-rag/) is helpful because retrieval often becomes a tool.
**Move on when:** you can define tools with schemas, run a multi-step agent loop with limits, and connect an agent to an MCP server you built yourself.

[← Level 3: RAG](../03-rag/) · [Back to the roadmap](../README.md) · Next: [Level 5: Evals →](../05-evals/)


## What the agent harness actually does

Models reason; the **harness** is the deterministic engineering layer around the model that makes an agent safe and predictable in production:

- **Loop control & budgets:** max-step caps, token/cost limits, wall-clock timeouts, and explicit stop conditions.
- **State & checkpointing:** persisting conversation/tool state so long-running or failed tasks can resume cleanly.
- **Context management:** compacting history, truncating noisy tool outputs, and injecting only relevant skills/tools per step.
- **Sandboxed tool execution & approval gates:** separating read-only tools from write/destructive tools with human-in-the-loop confirmation, retries, and structured error recovery.

---

## Curated courses

### 1. [Hugging Face AI Agents Course](https://huggingface.co/learn/agents-course/unit0/introduction)
- **Provider:** Hugging Face
- **Free or Paid:** Free (certificate of completion is free)
- **Hours:** ~15–20 hrs (est.; HF recommends 3–4 hrs per week per chapter across the core units)
- **One-line take:** The most complete free agents course, going from what an agent is to building them with smolagents, LlamaIndex, and LangGraph, and ending in a final project on the GAIA benchmark.
- **Who should skip it:** People who want a one-hour overview. It's a multi-week commitment.

### 2. [Functions, Tools and Agents with LangChain](https://www.deeplearning.ai/courses/functions-tools-agents-langchain)
- **Provider:** DeepLearning.AI (with LangChain)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 54m
- **One-line take:** The clearest short explanation of tool calling: how function schemas are passed to the model, how the model chooses a tool, and how that becomes an agent loop.
- **Who should skip it:** Developers already shipping tool-calling agents. It stays at the fundamentals.

### 3. [MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic)
- **Provider:** DeepLearning.AI (with Anthropic)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 58m
- **One-line take:** The fastest way to understand MCP: you'll build MCP servers and clients and see why a standard protocol beats one-off tool integrations.
- **Who should skip it:** People who don't yet understand tool calling. Do course 2 first.

### 4. [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course/unit0/introduction)
- **Provider:** Hugging Face (with Anthropic)
- **Free or Paid:** Free (certificate of completion is free)
- **Hours:** ~12–16 hrs (est.; HF recommends 3–4 hrs per week per chapter across 4 units)
- **One-line take:** A deeper, project-driven MCP course that goes from protocol basics to end-to-end MCP apps and custom workflow servers, including a pull request agent.
- **Who should skip it:** Anyone who only needs to *use* existing MCP servers. Course 3 is enough for that.

### 5. [AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph)
- **Provider:** DeepLearning.AI (with LangChain)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 47m
- **One-line take:** Builds an agent from scratch and then in LangGraph, covering persistence and human-in-the-loop, which are the controls multi-step agents need in production.
- **Who should skip it:** People who haven't built a basic tool-calling agent. Start with course 1 or 2.

**Also worth a look:** [Hugging Face Context Course](https://huggingface.co/learn/context-course/unit0/introduction) (free, ~10–15 hrs est.) covers skills, MCP, plugins, subagents, and hooks. [Microsoft AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) (free, 18 lessons) is a good alternative survey with design patterns.

---

## Hands-on project: MCP Server + Harnessed Multi-Step Agent

**Problem statement:** Teams want an assistant that can answer questions about internal data *and* take small actions, like looking up a record or creating a ticket, without letting it run wild. Build an MCP server that exposes a few safe tools, then an agent that uses them across multiple steps.

**Suggested stack:** Python with the official [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) or TypeScript with the [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk), an LLM API with tool calling, SQLite or a JSON file as the data source, and MCP Inspector for testing.

**Deliverables:**
- An MCP server exposing at least three tools, e.g. `search_docs` (read-only), `get_record` (read-only), and `create_ticket` (write), each with a typed input schema and clear descriptions.
- A note marking each tool as read-only or write, with write tools requiring explicit confirmation before they run.
- An agent client that connects to the MCP server, discovers tools, and completes multi-step tasks (e.g. "Find the open incidents for service X and open a ticket summarizing them").
- A lightweight **agent harness** around the loop: maximum step count, per-tool timeouts, structured retry/error handling, state persistence, and a clear stop condition.
- A trace log of each run showing the steps, tool calls, arguments, and results.
- A README with setup steps and 5 example tasks with expected behavior.

**Done when:**
- [ ] The server works in MCP Inspector independently of your agent.
- [ ] The agent completes at least 4 of the 5 example tasks, and the trace log shows why any failure happened.
- [ ] A write action never runs without confirmation, and the loop always stops at the step limit.
