# RAG Chatbot over My Course Notes

[![CI](https://github.com/LuchezarRadenkov/rag-course-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/LuchezarRadenkov/rag-course-assistant/actions/workflows/ci.yml)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LuchezarRadenkov/rag-course-assistant/blob/main/rag_chatbot.ipynb)

A Retrieval-Augmented Generation chatbot that answers questions about my deep learning course notes (Markdown + PDF, Bulgarian and English) and **cites its sources**. Every stage is built by hand so it can be inspected: loading, chunking, embeddings, vector search, BM25, hybrid fusion, prompting, evaluation and a chat UI.

**Stack:** Python · sentence-transformers (multilingual-e5) · FAISS · BM25 (hand-written) · Claude API · Hugging Face transformers (Qwen2.5) · Gradio · pypdf

```
question ─► embed ─► FAISS (dense) ─┐
         └► BM25 (keywords) ────────┴► RRF fusion ─► top-k chunks ─► LLM with cite-only prompt ─► answer + [sources]
```

## Highlights

- **Loading:** per-page PDF and per-section (`##`) Markdown, metadata kept for citations
- **Chunking:** recursive splitter (700 chars, 120 overlap) with a contextual header (document + section title) prepended to each chunk
- **Retrieval:** `intfloat/multilingual-e5-small` with `query:`/`passage:` prefixes in a FAISS inner-product index; BM25 written from scratch; hybrid with Reciprocal Rank Fusion
- **Grounded generation:** excerpts wrapped in tags, the model must answer only from them and cite, or say it doesn't know
- **Three LLM backends:** Claude (API key from Colab Secrets), local Qwen2.5-3B-Instruct on a free T4, or `none` (shows the retrieved excerpts only)
- **Evaluation:** 20 labelled questions, Hit@1/3/5 and MRR per retriever (dense vs BM25 vs hybrid)
- **UI:** Gradio chat with sources shown under each answer

## Results (retrieval)

| Retriever | Hit@1 | Hit@3 | MRR |
|---|---|---|---|
| Dense (e5) | | | |
| BM25 | | | |
| Hybrid (RRF) | | | |

> Fill in after the Colab run with e5 embeddings. (A TF-IDF fallback used for offline testing scored Hit@1 0.80 / 0.85 / 0.80.)

## Run it

**Colab:** click the badge, add `ANTHROPIC_API_KEY` in 🔑 Secrets (optional), *Run all*. Sample notes are in `sample_docs/` and embedded in the notebook; point `DOCS_DIR` at your own PDFs to index them.

## Notes

The notebook's explanations and most sample notes are in Bulgarian; code is in English.

## Next steps

Cross-encoder reranking (bge-reranker-v2-m3), relevance threshold, query rewriting, LLM-as-judge / Ragas evaluation, metadata filters, streaming, Hugging Face Spaces deployment.
