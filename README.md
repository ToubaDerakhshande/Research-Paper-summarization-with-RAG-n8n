<div align="center">

# 📑 Academic Paper Agentic RAG Assistant

✨ **Automated PDF Parsing, Metadata-Aware Chunking, Embedded Vector Retrieval, and Executive Peer-Review Synthesis in n8n** ✨

[![n8n](https://img.shields.io/badge/n8n-Workflow-ff6d5a?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-6366f1?style=flat-square)](https://openrouter.ai)
[![Cohere](https://img.shields.io/badge/Embeddings-Cohere-39594d?style=flat-square)](https://cohere.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

</div>

---

## 🌟 Overview
Reading long academic preprints and research papers often requires extracting key contributions while filtering out nonessential derivations and dense mathematical notation. **Academic Paper Agentic RAG Assistant** is a self-contained n8n workflow that ingests research PDFs through an interactive form, extracts clean text, segments standard sections (Abstract, Methods, Results, Conclusion), embeds content into an in-memory vector store using Cohere, and prompts an OpenRouter-backed AI Agent to synthesize a left-aligned, executive peer-review report without math or Markdown heading clutter.

---

## 🔥 Key Features

- 📥 **Interactive Form Trigger:** Allows researchers to drag and drop or upload PDF research papers directly through a native n8n web form.
- 🧩 **Rule-Based Academic Parsing:** JavaScript code detects academic section headers, binds unique `paper_id` tags, preserves title metadata, and handles unformatted preprints with safe fallback chunking.
- 🧠 **Embedded Zero-Cost Vector Store:** Uses n8n's native **Simple Vector Store** paired with **Cohere Embeddings** (`embed-multilingual-v3.0`), eliminating the need for paid cloud vector databases or local Qdrant instances.
- 🤖 **Agentic Literature Grounding:** Equips the AI Agent with vector retrieval capabilities (`Simple Vector Store1` tool) to query indexed context during evaluation.
- 📑 **Clean Executive Form Output:** Enforces strict left-aligned output, suppresses LaTeX/math notation, removes `#` Markdown heading markers, and renders the synthesis directly on the final form completion screen.

---

## ⚙️ Quick Workflow Flow

1. 📤 **Form Submission:** User uploads an academic `.pdf` file via the `On form submission` trigger.
2. 📄 **Text Extraction:** `Extract PDF Text` extracts raw text from the uploaded binary file.
3. 🏷️ **Section Parsing & Tagging:** `Section Parser & Metadata Tagging` parses sections, creates chunks, and assigns title and paper ID metadata.
4. 🗄️ **Vector Indexing:** `Simple Vector Store` embeds and inserts document chunks into memory using `Embeddings Cohere`.
5. 🔍 **AI Synthesis & Retrieval:** `AI Agent` queries indexed content using its vector search tool, processes the context via `OpenRouter Chat Model`, and builds a structured evaluation.
6. 📊 **Render & Display:** The final `Form` node displays the synthesized peer-review report cleanly to the user.

---

## 🛠️ Prerequisites & Setup

1. **Import Workflow:** 
   - Open your n8n workspace.
   - Go to **Workflows** → **Import from File** and select `Research Paper Summarization with RAG.json`.
2. **Configure Credentials:**
   - **OpenRouter API:** Add your API key to the `OpenRouter Chat Model` node (uses free-tier models like `meta/muse-ember-1.1:free`).
   - **Cohere API:** Add your Cohere credential to the `Embeddings Cohere` node.
3. **Execute & Test:**
   - Open the **Form Trigger** URL.
   - Upload any academic PDF paper and submit.
   - View the generated executive peer-review summary directly on the response page.

---

## 💡 Troubleshooting & Limitations

- **Complex Multi-Column PDFs:** Two-column conference formats with inline graphics may occasionally merge adjacent lines during raw extraction. The parser's 1500-character chunking and fallback boundaries mitigate context loss.
- **Token Limits:** The workflow restricts prompt context to the top 4,000 characters to keep execution fast and prevent gateway timeouts on free-tier LLM endpoints.
- **In-Memory Store Persistence:** `Simple Vector Store` runs in n8n's active execution memory. It requires zero database infrastructure, making it ideal for lightweight, per-session document analysis.

---

<div align="center">
  <sub>Built with ❤️ using n8n, Cohere, and OpenRouter</sub>
</div>
