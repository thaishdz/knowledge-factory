---
title: Chunking
type: topic
tags: [rag, chunking, preprocessing]
sources:
  - raw/articles/rag-chunking-phase.md
created: 2026-12-03
updated: 2026-12-03
---

# Chunking

Chunking is breaking documents into appropriately sized chunks that each contain semantically relevant content. According to the source it is crucial to a successful [[rag]] implementation: the chunking approach is a semipermanent design choice, and the right one depends on the document type and structure.

## Content

### Why it matters
- Passing entire documents or oversized chunks is expensive, can overwhelm the model's token limits and does not give the best results.
- Passing information that is irrelevant to the query can produce inaccurate or unrelated answers. Effective chunking and search should pass relevant information and remove irrelevant information, minimizing false positives and false negatives.
- Chunks that are too small and lack enough context to answer the query also give poor results, and relevant context spread across several chunks may not be captured.

### Loading and chunking
The document is first loaded into memory; the chunking code works on that in-memory representation. Loading can be combined with chunking or separated.
- **Separate** when you want to encapsulate preprocessing in the loading code (remove watermarks, headers and footers; replace image references with descriptions; copy images to file storage; reformat tables; define structure from headings), persist the loaded result to inspect it or reuse it across chunking experiments, or run both in different processes (for example, to remove personal data or scale compute independently).
- **Combine** in most cases, as it is simpler. Recommendation: start combined and separate only when the solution requires it. If separated, avoid converting to an intermediate format, which can lose data.
- For formats like HTML, make sure the parser keeps the tags that reference images, so the chunking code can identify them.

### Chunking approaches
The source says several approaches can be combined, and rates engineering effort and processing cost for each as subjective, for relative comparison only.

| Approach | What it does | Effort / cost | Suited to |
|---|---|---|---|
| Fixed-size with overlap | Splits by a fixed number of characters or tokens, with overlap between chunks; chunks can span several sentences | Low / Low | Unstructured text (surveys, forum posts, reviews, emails, notes) |
| Sentence-based | Chunks made of complete sentences; the fallback when nothing else fits; a chunk may miss the full context of an idea | Low / Low | Unstructured prose (feedback, novels, essays) |
| Semantic | Uses [[embeddings]] to group conceptually similar content across a document; needs complex custom logic | High / High | Documents with topical overlap across sections (financial, healthcare) |
| Custom code | Parses with custom code (for example regular expressions) when the structure is known or can be inferred | Medium / Low | Semi-structured documents with inferable structure (patents, papers, policies, scripts) |
| Language model augmentation | A language model writes text representations of images or summaries of tables, which become chunks; often combined with other approaches | Medium / High | Images, tables, meeting or podcast transcripts |
| Document layout analysis | OCR plus deep learning models extract structure (headers, tables, figures) and text; you still write code against the resulting model | Medium / Medium | Semi-structured documents (news articles, web pages, resumes) |
| Prebuilt model | Services with models trained for document types (invoices, W-2 forms) | Low / Medium-High | Structured documents with an existing model |
| Custom model | Built when a highly structured document has no prebuilt model | High / Medium-High | Technical manuals, academic transcripts, maintenance schedules |
| Graph-based | Iterative: a language model finds entities in initial chunks (for example paragraph-based) and builds a graph of their relationships | High / High | Diverse statistical data, unplanned quantitative queries across documents |

Details worth keeping:
- **Fixed-size**: the source advises visualizing the chunks with an exploratory tool, and using BERT tokens instead of character counts because they follow meaningful language units and preserve more semantic information. Tool examples named: LangChain recursive text splitter, Hugging Face chunk visualizer.
- **Language model augmentation**: if the text around an image helps answer the requirement questions, pass it to the model too, and test whether it helps. If an image description is split into several chunks, include the image URL in each one so metadata is returned for every query the image serves.
- **Vendor services (Microsoft Azure)**: the source also presents Azure Content Understanding (a multimodal service that combines extraction, classification, generation and segmentation, with prebuilt analyzers for RAG) and Azure Document Intelligence (layout and prebuilt/custom models). Both are cloud services that require uploading documents, so security and compliance must allow it. Other tools named include Donut, Layout Parser, LayoutLMv3, Tesseract, Microsoft GraphRAG and Neo4j.

### Document structure
The degree of structure is a good starting point for choosing an approach, though there are no fixed rules.

| Structure | Description | Examples | Typical approaches |
|---|---|---|---|
| Structured (fixed-format) | Defined layout; data at fixed locations; may be scanned or hand-filled, hard for plain text parsing | W-2 forms, insurance cards | Prebuilt and custom models |
| Semi-structured | No fixed format but a consistent schema or layout elements | Invoices, receipts, web pages, Markdown files | Document analysis models (custom models if no prebuilt one exists) |
| Inferred | Has structure but not written in markup, so it must be inferred | Laws, scripts, manufacturing specifications | Custom code, custom models |
| Unstructured | Little or no structure | Surveys, forum posts, reviews, emails, notes | Sentence-based or fixed-size with overlap |

For inferred structure, the source says a custom model may pay off for a whole collection of similar documents (all EU regulations), while custom code may be more cost effective for a single document.

### Economics
- **Overall cost factors**: number of unique chunking implementations (each has engineering and maintenance costs), per-document cost of each (better chunks can cost more, for example a prebuilt model versus pure text parsing), number of initial documents and number of incremental documents.
- **Images**: describing an image with a language model costs extra and larger images cost more. Use document analysis to decide which images are worth chunking. Options to filter: an image analysis service (classify, tag, detect logos), a multimodal service, your own classifier (consider build, host and maintain costs) or a language model (more flexible, less predictable). Compare the options experimentally.
- **Caching**: key the result by a hash of the image (Cache-Aside pattern). Workflow: check the cache; otherwise classify and cache the result; if the image adds value, generate the description and cache it.
- Embedded media is normally processed with language models that generate descriptions, which are then chunked. Passing media as-is to a multimodal model at inference time does not affect chunking economics.

### Experimentation
Any approach may fit any document type (sentence-based for structured documents, a custom model for unstructured ones). The source advises testing each approach, weighing available resources, their technical skill and the document volume, and observing the trade-offs. Because changing strategy can affect downstream processes, compare approaches thoroughly before production.

## Open questions

- The source gives no concrete chunk sizes or overlap values; it only says to find them by exploratory analysis per document type.
- The effort and cost ratings are subjective and vendor-oriented (Azure); there is no benchmark of retrieval quality per approach.
- The "chunk enrichment phase" that follows in the source series is not covered by any source in the wiki.

## Related
- [[rag]]
- [[embeddings]]

## Sources
- `raw/articles/rag-chunking-phase.md` (link-only, see `raw/SOURCES.md`)
