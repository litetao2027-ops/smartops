# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

SmartOps (智慧运维助手) — Enterprise intelligent ops system based on FastAPI + LangChain + LangGraph, with RAG knowledge-base Q&A and Plan-Execute-Replan AIOps diagnostics. LLM via Alibaba DashScope (Qwen) in OpenAI-compatible mode. Vector store is Milvus.

## Commands

```bash
# Linux/macOS (see Makefile for full list)
make dev           # Dev mode with hot reload (foreground)
make start         # Start all services (Docker → MCP → FastAPI, background)
make stop          # Stop all services
make format        # ruff format (fallback: black)
make lint          # ruff check
make type-check    # mypy app/
make test          # pytest (no tests/ dir exists yet, will no-op)

# Windows (no make)
.\start-windows.bat    # Start all services in new windows
.\stop-windows.bat     # Stop all services

# Manual service startup (must follow this order)
docker compose -f vector-database.yml up -d          # 1. Milvus
python mcp_servers/cls_server.py                     # 2. CLS MCP (port 8003)
python mcp_servers/monitor_server.py                 # 2. Monitor MCP (port 8004)
python -m uvicorn app.main:app --host 0.0.0.0 --port 9900  # 3. FastAPI (port 9900)
```

Python >=3.11, <3.14. Use `uv` for dependency management: `uv venv && uv pip install -e .`

## Architecture

```
FastAPI lifespan (app/main.py)
  └─ connects Milvus at startup
  └─ registers routers: health, chat, aiops, file
  └─ serves static/ at /

API layer (app/api/)
  ├─ chat.py    → POST /api/chat, /api/chat_stream (SSE), /api/chat/clear, /api/chat/session/{id}
  ├─ aiops.py   → POST /api/aiops (SSE stream)
  ├─ file.py    → POST /api/upload, /api/index_directory
  └─ health.py  → GET /api/health

Services layer (app/services/)
  ├─ rag_agent_service.py    → LangGraph agent (ChatQwen + tools + MemorySaver checkpointer)
  ├─ aiops_service.py        → Plan-Execute-Replan StateGraph (planner → executor → replanner loop)
  ├─ vector_store_manager.py → LangChain Milvus VectorStore wrapper
  ├─ vector_embedding_service.py → DashScope text-embedding-v4 (OpenAI-compatible, 1024-dim)
  ├─ vector_search_service.py
  ├─ vector_index_service.py → File-to-chunk-to-vector indexing pipeline
  └─ document_splitter_service.py

Agent layer (app/agent/)
  ├─ mcp_client.py           → Global singleton MultiServerMCPClient with exponential-backoff retry interceptor
  └─ aiops/
      ├─ state.py            → PlanExecuteState TypedDict (input, plan, past_steps, response)
      ├─ planner.py          → Queries knowledge base for context, then generates step plan via structured output
      ├─ executor.py         → Takes first plan step, binds tools to LLM, executes via ToolNode
      └─ replanner.py        → Decides: respond (generate report) | continue | replan. Enforces max 8 steps.
```

## Critical patterns

### Module-level singletons (import-side-effect)
These are instantiated at import time — do not add heavy work to their `__init__` or you'll block startup:
- `app.config.config` — Pydantic `Settings` from `.env`
- `app.core.milvus_client.milvus_manager` — Milvus connection manager
- `app.services.vector_store_manager.vector_store_manager` — LangChain Milvus wrapper (calls `milvus_manager.connect()` on init)
- `app.services.vector_embedding_service.vector_embedding_service` — DashScope embeddings client
- `app.services.rag_agent_service.rag_agent_service` — RAG agent
- `app.services.aiops_service.aiops_service` — AIOps diagnostic service

### pymilvus ORM alias monkeypatch
`milvus_client.py:18-41` monkeypatches `pymilvus.MilvusClient.__init__` to force `_using = "default"`. This is required because `langchain_milvus` creates clients with auto-generated aliases that aren't registered in `pymilvus.orm.connections`. Do not remove this patch.

### Milvus collection config
- Collection name: `"biz"` (hardcoded)
- Vector dimension: `1024` (matching text-embedding-v4)
- Dimension mismatch → collection is auto-dropped and recreated (**data loss**)
- Schema: `id` (VARCHAR PK), `vector` (FLOAT_VECTOR 1024), `content` (VARCHAR 8000), `metadata` (JSON)

### LLM pattern
Two approaches coexist in the codebase:
- `ChatOpenAI` via `LLMFactory` (app/core/llm_factory.py) — generic OpenAI-compatible client to DashScope
- `ChatQwen` from `langchain_qwq` (used in planner, executor, replanner, rag_agent_service) — native Qwen integration

Both point to the same DashScope endpoint. `ChatQwen` is preferred in newer code.

### MCP integration
Two FastMCP servers (`mcp_servers/`) run as separate processes:
- **CLS** (port 8003): log search, topic lookup, timestamp tools
- **Monitor** (port 8004): CPU/memory metrics query

Both currently return **mock/simulated data**. To connect real Tencent Cloud CLS, configure `TENCENTCLOUD_SECRET_ID`/`TENCENTCLOUD_SECRET_KEY` and replace the mock logic.

The MCP client in `app/agent/mcp_client.py` is a global singleton with a retry interceptor (exponential backoff, max 3 attempts). Both RAG agent and AIOps agent load MCP tools at runtime via `get_mcp_client_with_retry()`.

### LangGraph flows
- **RAG chat**: `create_agent(model, tools, checkpointer)` — standard agent loop with `MemorySaver` for session persistence. Message trimming at >7 messages.
- **AIOps**: Custom `StateGraph` — `planner → executor → replanner → (executor | END)`. Replanner enforces step limits (max 8 total, no replan after 5 executed) to prevent infinite loops.

### Logging
Loguru auto-configured in `app/__init__.py` import: console (colorized) + daily rotating file at `logs/app_YYYY-MM-DD.log` (7-day retention, gzip compression, async writes).

### No tests
There is no `tests/` directory. `make test` and `pytest` will no-op.
