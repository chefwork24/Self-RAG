# Self-RAG with LangChain & Groq

This project demonstrates a **Retrieval-Augmented Generation (RAG)** workflow where documents are retrieved from the web, stored in a vector database, and used to generate context-aware responses with **Groq LLMs**. It also includes a **retrieval grader** that filters irrelevant documents before passing them to the generator, implementing a *self-checking RAG pipeline*.

---

## 🚀 Features
- Fetch documents from the web
- Chunk and embed text using **HuggingFace embeddings**
- Store and query documents with **ChromaDB**
- **Retrieval Grader**:
  - Uses an LLM to assess document relevance
  - Filters out non-relevant documents
- **Answer Generation**:
  - Uses **Groq models** (e.g., `llama-3.3-70b-versatile`)
  - Prompting via **LangChain hub**
  - Produces context-grounded answers

---
