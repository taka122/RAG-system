# RAG-system environment

This repo is prepped with the minimum pieces for a local RAG playground and a Colab notebook ready to run a simple RAG flow.

- Python 3.11 (Homebrew) is installed at `/opt/homebrew/bin/python3.11`.
- Virtual environment: `.venv` created with Python 3.11.
- Dependencies: `pip install -r requirements.txt` already run inside `.venv`.
- Secrets: use `.env` (see `.env.example`) for `OPENAI_API_KEY`.

## Quick start

1) Activate the venv: `source .venv/bin/activate`
2) Copy env template: `cp .env.example .env` and set `OPENAI_API_KEY`.
3) Reinstall (if needed): `pip install -r requirements.txt`
4) Verify imports:
   ```bash
   python - <<'PY'
   import sys
   import chromadb, faiss, pypdf
   import tiktoken
   import openai

   print("Python:", sys.version.split()[0])
   print("chromadb:", chromadb.__version__)
   print("faiss:", faiss.__version__)
   print("pypdf:", pypdf.__version__)
   print("openai:", openai.__version__)
   PY
   ```

## Colab notebook (ready-to-run)

- Open `colab_rag_demo.ipynb` in Google Colab.
- Run the first cell to install deps.
- Set `OPENAI_API_KEY` when prompted (or pre-set as an env var in the Colab runtime).
- The notebook will:
  - Download 3 sample PDFs from the URLs defined in the config cell.
  - Load and chunk them with `PyPDFLoader` + `RecursiveCharacterTextSplitter`.
  - Create embeddings with `OpenAIEmbeddings` and build a FAISS vector store.
  - Read queries from `query_list.csv` and answer them via `ChatOpenAI(model='gpt-3.5-turbo')`.

You can swap the PDF URLs or the query CSV as needed; everything else will run as-is once the API key is provided.

## What is installed

- `openai`: API client for chat and embeddings.
- `chromadb`: local vector DB (persist to disk via `CHROMA_PERSIST_DIR`).
- `faiss-cpu`: optional in-memory vector index.
- `tiktoken`: tokenizer for OpenAI models.
- `pypdf`: PDF loader; text files need no extra deps.
- `python-dotenv`: load `.env` during development.

## Notes

- If you prefer local embeddings, install extras: `pip install "sentence-transformers>=3.0.0"`.
- Keep `.venv` out of Git; `.gitignore` already covers it.
- Python 3.13 is also present on this machine, but the project uses Python 3.11 for dependency compatibility.
