# Ask your text: a small RAG app

Paste text, index it, ask questions, get answers with inline citations `[1] [2]` that map to the source snippets below the answer. Includes request timing and rough token/cost estimates.

## Architecture

```mermaid
flowchart LR
  UI[Browser UI<br/>static/index.html] -->|POST /api/ingest| API[FastAPI]
  UI -->|POST /api/ask| API
  API -->|chunk + embed passages| JE[Jina embeddings v3]
  API -->|upsert| Q[(Qdrant Cloud<br/>index: rag-docs, 1024-d cosine)]
  API -->|embed query| JE
  Q -->|top 30 by cosine| M[MMR to 15]
  M --> RR[Jina reranker v2]
  RR -->|top 5 above min score| LLM[Groq llama-3.3-70b]
  LLM -->|answer with citations| API --> UI
```

API keys live only in server env vars. The browser never sees them.

## Providers and settings

| Stage | Choice | Notes |
|---|---|---|
| Vector DB | Qdrant Cloud (free 1 GB cluster) | collection `rag-docs`, **1024 dims**, cosine, keyword index on `doc_id` |
| Embeddings | Jina `jina-embeddings-v3` | `retrieval.passage` for chunks, `retrieval.query` for questions; Matryoshka dim set to 1024 |
| Chunking | ~1000 tokens, 120 token overlap (12%) | tiktoken `cl100k_base` (falls back to chars/4); packs sentences, never cuts mid-sentence |
| Chunk metadata | `source`, `title`, `section`, `position`, `tokens`, `doc_id`, `text` | `section` = nearest preceding `#` heading |
| Retriever | top-30 cosine, then MMR to 15 (λ=0.7) | MMR runs client-side on returned vectors |
| Reranker | Jina `jina-reranker-v2-base-multilingual`, keep top 5 | drops results under `RERANK_MIN_SCORE` (0.1) |
| LLM | Groq `llama-3.3-70b-versatile`, temp 0.1 | prompt forces `[n]` citations and a `NO_ANSWER` sentinel |

**Upsert strategy:** `doc_id = sha1(title)`. Ingest deletes all points with that `doc_id`, then upserts chunks with deterministic IDs (`uuid5(doc_id:position)`). Re-indexing the same title replaces it cleanly; no stale chunks remain if the document got shorter.

**No-answer handling:** if the index is empty, nothing clears the rerank threshold, or the model returns `NO_ANSWER`, the UI shows a plain "couldn't find an answer" message and no sources. When nothing clears the threshold, the LLM isn't called at all.

## Quick start

```bash
cp .env.example .env        # fill in QDRANT_URL, QDRANT_API_KEY, JINA_API_KEY, GROQ_API_KEY
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload   # http://localhost:8000
```

Free keys: [cloud.qdrant.io](https://cloud.qdrant.io), [jina.ai](https://jina.ai), [console.groq.com](https://console.groq.com).

## Deploy (free)

- **Render:** push to GitHub, New → Blueprint (uses `render.yaml`), set the env vars in the dashboard.
- **Hugging Face Spaces:** create a Docker Space, push this repo, add the env vars as Secrets (the Dockerfile defaults to port 7860).
- Set `ADMIN_TOKEN` on any public deployment so strangers can't write to your index. Enter it in the UI's token field.

## Remarks: limits and tradeoffs

- **Cost numbers are estimates.** Prices come from env vars (`PRICE_*`) and may drift from provider pricing. Jina's embed and rerank token counts are used as reported; free-tier usage is actually $0.
- **Single shared index.** All visitors query the same collection; there is no per-user isolation. Fine for a demo, not for private data.
- **Plain text only.** No PDF/HTML parsing. Sentence packing collapses paragraph breaks inside a chunk.
- **Heading detection is Markdown-only** (`#`). Unstructured text gets section "Introduction".
- **Rerank threshold is a heuristic.** 0.1 suits Jina v2 scores; tune it on your corpus. Too high gives false "no answer", too low gives weak answers.
- **MMR is client-side** over 30 candidates: cheap, but diversity is limited to that pool. Pure semantic retrieval can miss exact-keyword matches (no hybrid/BM25).
- **Citation checking is shallow.** We verify which `[n]` the model used, not whether each claim is truly supported.
- **Free-tier latency.** Render free instances sleep after idle (cold start ~30–60 s), and each query makes three network hops (Jina embed, Jina rerank, Groq).
- **No rate limiting or streaming** in this version; both are straightforward additions (slowapi, SSE).
