# Level 1: Start Here

> **Python, APIs, and setup for people coming from other roles.**

You don't need a computer science degree to build production AI. You do need to be comfortable writing small Python programs, calling HTTP APIs, working in a terminal and editor, and keeping API keys out of your code. This level gets you there.

**Prerequisites:** none beyond basic computer use.
**Move on when:** you can write a Python script that calls an API, handles errors, reads a secret from an environment variable, and prints or saves the result.

[← Back to the roadmap](../README.md) · Next: [Level 2: First LLM Call →](../02-first-llm-call/)

---

## Curated courses

### 1. [AI Python for Beginners](https://www.deeplearning.ai/courses/ai-python-for-beginners)
- **Provider:** DeepLearning.AI
- **Free or Paid:** Free (certificate requires DeepLearning.AI Pro)
- **Hours:** 11h 30m
- **One-line take:** The friendliest on-ramp here: it teaches Python by having you use an AI assistant to write, test, and debug code, which is how most people actually work now.
- **Who should skip it:** Experienced developers who already write Python daily, and anyone who wants deep computer science fundamentals rather than practical scripting.

### 2. [CS50's Introduction to Programming with Python](https://cs50.harvard.edu/python/)
- **Provider:** Harvard University (CS50)
- **Free or Paid:** Free (optional verified certificate via edX is paid)
- **Hours:** ~100–200 hrs (est.; CS50's FAQ estimates 10–20 hrs per week of problem sets across 10 weeks)
- **One-line take:** The most rigorous free Python course available, and the problem sets force you to actually write code instead of watching someone else do it.
- **Who should skip it:** People who need to reach their first LLM call within a couple of weeks. Come back to it later to deepen your fundamentals.

### 3. [Get Started with Python Programming: Part 1 - Fundamentals](https://learn.microsoft.com/en-us/training/paths/get-started-with-python-fundamentals/)
- **Provider:** Microsoft Learn
- **Free or Paid:** Free
- **Hours:** 3h 12m
- **One-line take:** A short, browser-friendly path through variables, data types, and decisions that also walks you through setting up VS Code.
- **Who should skip it:** Anyone who already knows Python basics, or who wants project-based practice. It stays at fundamentals.

### 4. [Python](https://www.kaggle.com/learn/python)
- **Provider:** Kaggle Learn
- **Free or Paid:** Free
- **Hours:** ~3 hrs (est.; Kaggle Learn courses are short, hands-on notebook courses, commonly 2–4 hrs)
- **One-line take:** Bite-sized notebook exercises you can finish in a few evenings. It's a good fit if you'd rather learn by doing than by watching lectures.
- **Who should skip it:** Complete beginners who need concepts explained slowly, and people focused on data science tooling beyond Python syntax.

### 5. [Anthropic API Fundamentals](https://github.com/anthropics/courses/tree/master/anthropic_api_fundamentals)
- **Provider:** Anthropic
- **Free or Paid:** Free course materials (running the notebooks calls the Claude API, which needs an API key and may cost money)
- **Hours:** ~3 hrs (est.)
- **One-line take:** The API half of this level. Six notebooks cover getting an API key, the messages format, model parameters, and streaming, which is exactly the setup you'll reuse for every LLM call later.
- **Who should skip it:** People who haven't written any Python yet. Do one of the Python courses above first.

---

## Hands-on project: "API Snapshot" CLI

**Problem statement:** Many people coming from other roles have never called an API from code. Build a small command-line tool that calls a public REST API, handles the messy realities (errors, timeouts, rate limits), and saves a clean result.

**Suggested stack:** Python 3.12+, [`httpx`](https://www.python-httpx.org/) or `requests`, `python-dotenv` for secrets, a public API that needs no key (for example the GitHub REST API) or one free-tier API that needs a key, so you practice secret handling.

**Deliverables:**
- A Git repo with a `README.md` that explains how to install and run the tool.
- A CLI, e.g. `python snapshot.py --repo microsoft/generative-ai-for-beginners`, that fetches data and prints a short summary.
- Output saved as JSON to a local `data/` folder.
- Secrets loaded from a `.env` file that is listed in `.gitignore`, plus a committed `.env.example`.
- Basic error handling for network failures, 404s, and rate limits, with helpful messages.

**Done when:**
- [ ] A fresh clone runs by following only the README.
- [ ] The tool exits cleanly with a clear message when the API is unreachable or returns an error.
- [ ] No API key or token appears anywhere in the committed code or git history.
- [ ] You can explain every line of your script to someone else.
