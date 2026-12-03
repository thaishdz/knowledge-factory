# Pending quiz · chunking-and-embeddings · 2026-12-03

HTML: `learner/cards/chunking-and-embeddings.html`

| id | type | page | question | expected answer |
|---|---|---|---|---|
| 1 | flashcard | [[chunking]] | Why does chunk size matter? What goes wrong if chunks are too big, and if too small? | Too big (or whole documents): expensive, can overwhelm token limits, no best results; irrelevant info gives inaccurate answers. Too small: not enough context to answer; relevant context spread across chunks may not be captured. |
| 2 | cloze | [[embeddings]] | A vector is computed for each data object at insert/update, and for each query with the ___ model used for the data. | same |
| 3 | explain | [[embeddings]] | Why would keyword/synonym search for "wine for seafood" miss a wine described as "good with fish", and why can embedding search find it? | Keyword search matches words, which differ; semantic search is by similarity of meaning: similar meaning gives close vectors, found by nearest-neighbor search. |
| 4 | compare | [[embeddings]] | word2vec/GloVe vs transformers (BERT): vectors, context, one limit each. | Dense static vector per vocabulary word (word2vec ~300 dims), context-agnostic, cannot represent polysemy; vs contextual embedding per occurrence, whole input considered, more compute/memory limiting input length. |
| 5 | flashcard | [[chunking]] | Typical chunking approaches per document structure (structured, semi-structured, inferred, unstructured). | Structured: prebuilt/custom models. Semi-structured: document analysis models. Inferred: custom code/custom models. Unstructured: sentence-based or fixed-size with overlap. A starting point, not a rule. |
| 6 | explain | [[embeddings]] | In RAG, how does chunking affect what embeddings represent? (page marks it as own inference) | What is embedded is a chunk, so how documents are split determines what each vector represents; the chunking source mentions embeddings for semantic chunking. |
