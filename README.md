# Academic Paper Summarization & RAG Assistant (n8n Workflow)

An automated, self-hosted n8n workflow designed for researchers to upload academic papers (PDF via Form), parse sections, index content in an embedded vector store, query prior literature using an AI Agent (OpenRouter + Cohere), and present clean, left-aligned executive peer-review syntheses directly through an interactive n8n form.

---

## Architecture Overview
```text
[n8n Form Trigger (PDF Upload)]
  │
  ▼
[Extract PDF Text]
  │
  ▼
[Section Parser & Metadata Tagging] (Custom Code Node)
  │
  ▼
[Simple Vector Store] (Mode: Insert / Key: vector_store_key)
  │ ▲
  │ │ (Embeddings: Cohere - embed-multilingual-v3.0)
  │ ▼
[AI Agent (Research Analyst)] ──► [OpenRouter Chat Model (meta/muse-ember-1.1:free)]
  │
  ├─► Tool: [Simple Vector Store1] (Mode: retrieve-as-tool)
  ▼
[n8n Form Response] (Displays Executive Summary & Evaluation)
