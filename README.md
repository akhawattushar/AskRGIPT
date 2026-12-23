# AskRGIPT — AI Assistant for RGIPT Students

AskRGIPT is a student-built question-answering interface focused on information about the Rajiv Gandhi Institute of Petroleum Technology (RGIPT).

> **Project status:** The React frontend is configured to call the Hugging Face Space `akhawattushar/askrgipt`. The repository also contains a separate FastAPI/RAG backend. These are distinct implementations; the React frontend currently connects to the Gradio Space, not to the FastAPI backend.

## Live interface

[Open AskRGIPT on Hugging Face](https://huggingface.co/spaces/akhawattushar/askrgipt)

The frontend's Gradio client connects to that Space and calls its `/predict` endpoint. Availability depends on the Space being deployed and awake.

## Current frontend

- React application built with Create React App.
- Chat interface with Markdown-rendered responses.
- Example questions for common RGIPT topics.
- Recent question history stored locally in the browser (up to 20 entries).
- The frontend connects to the Gradio Space using `@gradio/client`.

### Run the frontend locally

Requirements: Node.js and npm.

```bash
cd frontend
npm install
npm start
```

The frontend expects the Hugging Face Space configured in `frontend/src/Chatbot.jsx`. It does not require a local backend when that Space is available.

## Gradio backend used by the live frontend

The root-level `app.py` defines a Gradio interface and calls the Groq API through the OpenAI-compatible Python client.

### Run locally

Requirements: Python and a Groq API key.

```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS/Linux
source .venv/bin/activate

python -m pip install -r requirements.txt
```

Set `GROQ_API_KEY` in your environment, then run:

```bash
python app.py
```

The Gradio app listens on port `7860`. Do not commit API keys or place them in frontend code.

## Separate FastAPI / retrieval prototype

The `backend/` directory contains another implementation:

- FastAPI endpoints, including `POST /query` and `GET /health`.
- ChromaDB persistent vector storage.
- Sentence-Transformers embeddings.
- Groq-powered response generation and a DuckDuckGo search helper.
- PDF/DOCX document-processing utilities.

This backend is separate from the Gradio Space integration used by the current React frontend. Its retrieval, data freshness, and deployment configuration should be validated before presenting it as the active production path.

To install its dependencies:

```bash
cd backend
python -m pip install -r requirements.txt
```

The FastAPI entry point is `backend/main.py`. It expects a configured `GROQ_API_KEY` and a usable local vector-store directory. The repository's current data and vector-store setup may need to be rebuilt for a fresh environment; see `DEPLOYMENT.md` before attempting deployment.

## Technology

| Component | Technologies |
|---|---|
| Frontend | React, JavaScript, React Markdown, Gradio Client |
| Live Gradio app | Python, Gradio, OpenAI-compatible client, Groq API |
| Separate retrieval backend | FastAPI, ChromaDB, Sentence Transformers, Groq, DuckDuckGo Search |
| Document processing | PyPDF2, python-docx |

## Accuracy and limitations

- This is an independent student project, not an official RGIPT service.
- Information about fees, hostel rules, admissions, placements, and schedules can change. Verify important decisions against current RGIPT notices and official sources.
- The root Gradio app contains a small, manually written RGIPT facts dictionary and generates responses with an LLM. It should not be described as a verified live institutional database.
- The separate FastAPI backend includes retrieval and web-search code, but that does not mean every response is guaranteed current or authoritative.
- Do not rely on generated answers as the sole source for official academic, financial, admission, or administrative decisions.

## Repository layout

```text
AskRGIPT/
├── app.py                 # Gradio app used by the Hugging Face Space
├── requirements.txt       # Root Gradio app dependencies
├── frontend/              # React chat interface
├── backend/               # Separate FastAPI and retrieval prototype
├── populate_vector_store.py
└── DEPLOYMENT.md
```

## Contributing

Improvements to source attribution, document freshness, retrieval evaluation, security, and deployment reproducibility are welcome. Keep credentials in environment variables and never commit `.env` files or API keys.
