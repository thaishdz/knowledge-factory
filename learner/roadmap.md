# Roadmap

**Goal:** "build a RAG system"

> The topic list and its order are the mentor's planning inference, not wiki content and not a claim about the topics. Statuses are computed from `index.md`, `wiki/` and `learner/review.md`.

Last refreshed: 2026-12-03

| # | Topic | Needs | Status | Wiki pages |
|---|---|---|---|---|
| 1 | RAG concept and pipeline overview | - | in wiki | [[rag]] |
| 2 | Chunking strategies | 1 | in wiki | [[chunking]] |
| 3 | Embeddings | 1 | in wiki | [[embeddings]] |
| 4 | Vector databases (storage and similarity search) | 3 | no source (deferred) | - |
| 5 | Retrieval (top-K, hybrid search, re-ranking) | 3, 4 | no source | - |
| 6 | Generation: injecting retrieved context into the LLM | 1, 5 | no source | - |
| 7 | Evaluating a RAG system | 5, 6 | no source | - |
| 8 | Limits of RAG and when to combine it with other approaches | 1 | in wiki | [[rag-vs-agent-memory-vs-llm-wiki]], [[reasoning-placement]] |

## Next step

Topics 2 and 3 are now `in wiki`. Run the pending quiz (`learner/cards/chunking-and-embeddings.html`) and paste the `QUIZ RESULTS` here to move them to `practiced`. Topic 4 (Vector databases) is deliberately deferred until you bring a dedicated source (e.g. ChromaDB docs); it blocks 5, 6 and 7 for now. Topic 8 is already in the wiki and can be quizzed with `quiz rag`.

## Changes

- 2026-12-03: chunking and embeddings moved from `no source` to `in wiki`; topic 4 marked as deferred by the human.
