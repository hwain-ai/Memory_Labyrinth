# Memory Labyrinth | Tech Stack

> **Language:** [한국어](../stack.md) | English

> **Stateful Multi-Agent System** — AI Game Backend featuring LangGraph-based stateful NPC Agents, Hybrid RAG Search, and a Dual-Memory Architecture

---

## Agentic AI Core

![LangChain](https://img.shields.io/badge/LangChain-v0.3-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-v0.2-FF6F00?style=for-the-badge&logo=langchain&logoColor=white)

| Technology | Role in Project |
|:----------:|:----------------|
| **LangChain** | LLM Orchestration, RAG Pipeline, and unified Embedding framework |
| **LangGraph** | Graph-based State Machine workflow for NPC Agents, multi-step conversation flow control |

---

## LLM Integration — Multi-Provider

![xAI](https://img.shields.io/badge/xAI_Grok-000000?style=for-the-badge&logo=x&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic_Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Google](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

| Model | Purpose |
|:-----:|:--------|
| **Grok-4-1 (xAI)** | Primary — NPC Intent Classification and response generation |
| **GPT-5-mini (OpenAI)** | Fact Extraction, Duplicate Detection |
| **text-embedding-3-small** | Primary Embedding Model (Vector Search) |

---

## RAG & Hybrid Search Pipeline

![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![PGroonga](https://img.shields.io/badge/PGroonga-FF6600?style=for-the-badge&logo=postgresql&logoColor=white)


| Component | Role |
|:---------:|:-----|
| **pgvector** | Vector Similarity Search (Cosine Distance) |
| **PGroonga** | Korean morphological analysis-based Full-text Search |
| **Hybrid Scoring** | 4-way weighted combination of Vector + Keyword + Recency + Importance |


---

## Memory Architecture

![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

| Layer | Technology | Description |
|:-----:|:----------:|:------------|
| **Short-term** | Redis | Session-based conversation context (24h TTL), real-time state management |
| **Long-term** | PostgreSQL + pgvector | Semantic long-term memory storage, persistent storage after fact extraction and duplicate detection |

---

## Observability & Evaluation

![Langfuse](https://img.shields.io/badge/Langfuse-000000?style=for-the-badge&logoColor=white)
![DeepEval](https://img.shields.io/badge/DeepEval-4A90D9?style=for-the-badge&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

| Tool | Purpose |
|:----:|:--------|
| **Langfuse** | LLM call tracing, token usage monitoring, cost analysis dashboard |
| **DeepEval** | NPC Persona consistency evaluation (Automated LLM Evaluation) |
| **pytest** | Unit/integration testing framework |

---

## Multimodal — Audio Processing

![Whisper](https://img.shields.io/badge/OpenAI_Whisper-412991?style=for-the-badge&logo=openai&logoColor=white)
![Typecast](https://img.shields.io/badge/Typecast_TTS-FF4081?style=for-the-badge&logoColor=white)

| Technology | Role |
|:----------:|:-----|
| **OpenAI Whisper** | Speech-to-Text (Korean speech recognition) |
| **Typecast API** | Text-to-Speech (per-NPC character voice synthesis) |

---

## Backend & API

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic_v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-D71F00?style=for-the-badge&logoColor=white)


| Technology | Role |
|:----------:|:-----|
| **FastAPI** | Async REST API server (ASGI) |
| **Pydantic v2** | Request/Response data validation & serialization |
| **SQLAlchemy 2.0** | ORM and Database Connection Pool management |
| **Uvicorn** | Production ASGI Server |

---

## DevOps & Infrastructure

![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)

| Technology | Role |
|:----------:|:-----|
| **Docker Compose** | PostgreSQL (ParadeDB) + Redis container orchestration |
| **GitHub Actions** | CI/CD — Automated NPC Persona evaluation pipeline |
| **uv** | High-speed Python package manager (pip replacement) |
| **Supabase** | Production PostgreSQL hosting |
