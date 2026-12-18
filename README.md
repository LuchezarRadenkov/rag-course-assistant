# rag-course-assistant

RAG chatbot over my deep learning course notes (markdown + pdf, mostly in Bulgarian). Answers with citations to the source section.

- chunking with section titles added to each chunk
- multilingual-e5 embeddings + FAISS, BM25, hybrid with RRF
- LLM: Claude API or Qwen2.5-3B on Colab
- 20 test questions to compare retrievers (Hit@k, MRR)
- Gradio chat

## Run

Open `rag_chatbot.ipynb` in Colab and run all. Sample notes are in `sample_docs/`. Set `DOCS_DIR` to use your own files.

## Results

| retriever | Hit@1 | Hit@3 | MRR |
|---|---|---|---|
| dense | | | |
| bm25 | | | |
| hybrid | | | |
