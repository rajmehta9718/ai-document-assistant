# AI Document Assistant

Production-ready AI Document Assistant using FastAPI, OpenAI embeddings, FAISS vector search, and RAG.

## Features

- Retrieval-Augmented Generation (RAG)
- FAISS-based semantic search
- Overlapping chunking
- Embedding and response caching
- Async API handling
- Rate limiting
- FastAPI Swagger docs

## Tech Stack

Python, FastAPI, OpenAI, FAISS, NumPy, Pydantic

## Run Locally

```bash
pip install -r requirements.txt
uvicorn main:app --reload
