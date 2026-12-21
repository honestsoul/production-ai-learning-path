# Level 3: RAG

> **Embeddings, vector search, hybrid search.**

Retrieval-augmented generation (RAG) is how most enterprise LLM apps use private data. The hard part isn't calling a vector database. It's chunking, choosing between keyword, semantic, and hybrid search, and knowing whether retrieval actually returned the right evidence.

**Prerequisites:** [Level 2](../02-first-llm-call/): prompting and structured output.
**Move on when:** you can explain embeddings, compare keyword, vector, and hybrid retrieval on your own data, and show answers that cite their sources.

[← Level 2: First LLM Call](../02-first-llm-call/) · [Back to the roadmap](../README.md) · Next: [Level 4: Agents and Tools →](../04-agents-and-tools/)

---

## Curated courses

### 1. [Retrieval Augmented Generation (RAG)](https://www.deeplearning.ai/courses/retrieval-augmented-generation)
- **Provider:** DeepLearning.AI
- **Free or Paid:** Paid (Professional Certificate on Coursera subscription; the first module can be previewed free)
- **Hours:** 26h 3m
- **One-line take:** The deepest RAG course on this list. It covers keyword, semantic, and hybrid search, chunking, query parsing, evaluation, and production concerns in one curriculum, which is why it's the one paid pick here.
- **Who should skip it:** Anyone who wants a quick overview. Take course 2 first, then decide whether you need the full program.

### 2. [Building and Evaluating Advanced RAG](https://www.deeplearning.ai/courses/building-evaluating-advanced-rag)
- **Provider:** DeepLearning.AI
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 2h 5m
- **One-line take:** The best free starting point: it builds a RAG pipeline with advanced retrieval methods like sentence-window and auto-merging retrieval, then evaluates it with RAG triad metrics.
- **Who should skip it:** People who already run RAG evaluation in production. It's an introduction to advanced techniques, not a deep dive.

### 3. [Advanced Retrieval for AI with Chroma](https://www.deeplearning.ai/courses/advanced-retrieval-for-ai)
- **Provider:** DeepLearning.AI (with Chroma)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 2m
- **One-line take:** Practical techniques for when naive top-k retrieval fails, including query expansion, cross-encoder reranking, and embedding adaptation.
- **Who should skip it:** Complete beginners to RAG. Do course 2 first so the baseline pipeline makes sense.

### 4. [Vector Databases: from Embeddings to Applications](https://www.deeplearning.ai/courses/vector-databases-embeddings-applications)
- **Provider:** DeepLearning.AI (with Weaviate)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 5m
- **One-line take:** Explains what's happening inside a vector database, including HNSW indexing and combining vector search with filters and keyword search, so you're not treating it as a black box.
- **Who should skip it:** People who only need to use a hosted vector store through its SDK and don't care how retrieval works underneath.

### 5. [Large Language Models with Semantic Search](https://www.deeplearning.ai/courses/large-language-models-semantic-search)
- **Provider:** DeepLearning.AI (with Cohere)
- **Free or Paid:** Free (accomplishment certificate requires DeepLearning.AI Pro)
- **Hours:** 1h 32m
- **One-line take:** A clear, hands-on comparison of keyword search, dense retrieval, reranking, and RAG, which makes the trade-offs behind hybrid search easy to see.
- **Who should skip it:** Learners who've already built and compared retrieval strategies. Much of it will be review.

---

## Hands-on project: Hybrid-Search Documentation Assistant

**Problem statement:** Internal documentation search often fails on exact terms like error codes, product names, or config keys when it relies only on embeddings, and fails on paraphrased questions when it relies only on keywords. Build a docs assistant that combines both and cites its sources.

**Suggested stack:** Python, an embedding model, a vector store that supports hybrid search or lets you combine BM25 with vector search (e.g. Chroma, Qdrant, Weaviate, or `rank-bm25` alongside any vector store), and an LLM API. TypeScript alternative: LlamaIndex.TS or LangChain.js.

**Deliverables:**
- An ingestion script that loads 20+ documents (public docs or your own notes), chunks them, and stores them with metadata.
- Three retrieval modes behind one function: keyword (BM25), vector, and hybrid (e.g. reciprocal rank fusion).
- An answer step that passes retrieved chunks to the model and returns an answer with citations to the source documents.
- `EVAL.md` with 15+ test questions, including exact-term and paraphrased queries, and a small table comparing hit rate of the top 3 results across the three modes.
- A README with an architecture diagram (even ASCII) of the pipeline.

**Done when:**
- [ ] Every answer includes citations, and the assistant says it doesn't know when retrieval finds nothing relevant.
- [ ] Your evaluation table shows at least one query where hybrid beats keyword and one where it beats vector-only, or explains why it didn't on your data.
- [ ] Re-running ingestion doesn't create duplicate chunks.
