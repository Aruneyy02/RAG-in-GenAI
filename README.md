<<<<<<< HEAD
# Folio - Document Q&A (RAG)

Folio is a Streamlit application that answers questions from uploaded PDF, DOCX, TXT, and Markdown files using Gemini embeddings and retrieval. Each generated response streams with numbered inline citations and an expandable sources panel displaying the supporting passages.

## Features

- **Document upload and library**: Upload multiple PDF, DOCX, TXT, and Markdown files, inspect indexed document counts, and manage or remove documents from the library.
- **Paragraph-aware chunking**: Splits extracted text along paragraph and sentence boundaries with configurable passage length and character overlap.
- **Cosine-similarity retrieval**: Searches normalized passage embeddings using cosine similarity with configurable top-k and minimum match thresholds.
- **Streaming answers with citations**: Streams grounded responses from Gemini with numbered inline citations and a dedicated sources panel.
- **Follow-up question handling**: Rewrites conversational follow-up questions into standalone search queries while keeping conversation context.
- **Light and dark themes**: Switch cleanly between Light and Dark themes directly from the sidebar.
- **Markdown conversation export**: Download the full conversation transcript and cited sources as a Markdown file.

## Installation

Create and activate a virtual environment, then install the required dependencies:

```bash
python -m venv .venv
# On Windows (PowerShell):
.venv\Scripts\Activate.ps1
# On macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

## Configuration

Provide a Google Gemini API key using either of the following methods:

- Set the `GEMINI_API_KEY` environment variable before starting the app.
- Paste your API key directly into the **Gemini API key** field in the sidebar.

Never commit your API key or `.streamlit/secrets.toml` / `.env` files to version control.

## Run

Start the Streamlit application with:

```bash
streamlit run app.py
```

## Project structure

- `app.py` — Main Streamlit application containing the UI, document ingestion, embedding, retrieval, and streaming generation logic.
- `requirements.txt` — Python package dependencies.
- `.gitignore` — Excludes environment files, secrets, Python cache, and virtual environments from Git.
- `README.md` — Project documentation and setup instructions.
=======
# RAG-in-GenAI
>>>>>>> 37596ddf5064a00e1cf43edbb3a7cfacdbbf8f83
