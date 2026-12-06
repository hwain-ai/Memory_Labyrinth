# Docker & Supabase Deployment Guide

> **Language:** [한국어](../DOCKER.md) | English

> Last Updated: 2026-02-03

This document covers local Docker environment setup and Supabase production deployment for the NPC system.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Local Docker Environment](#2-local-docker-environment)
3. [Supabase Production Deployment](#3-supabase-production-deployment)
4. [Database Schema](#4-database-schema)
5. [Environment Differences](#5-environment-differences)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. Architecture Overview

### 1.1 Infrastructure Architecture

```mermaid
flowchart TB
    subgraph Local["Local Development Environment"]
        A[FastAPI Server<br/>localhost:8000]
        B[(ParadeDB<br/>Docker<br/>localhost:5435)]
        C[(Redis<br/>Docker<br/>localhost:6379)]
    end
    
    subgraph Production["Production Environment"]
        D[FastAPI Server<br/>Cloud Run / EC2]
        E[(Supabase PostgreSQL<br/>pgvector + PGroonga)]
        F[(Redis Cloud<br/>Upstash / ElastiCache)]
    end
    
    A <--> B
    A <--> C
    D <--> E
    D <--> F
    
    style A fill:#fff3e0,color:#000
    style B fill:#e8f5e9,color:#000
    style C fill:#ffecb3,color:#000
    style D fill:#fff3e0,color:#000
    style E fill:#e8f5e9,color:#000
    style F fill:#ffecb3,color:#000
```

### 1.2 Tech Stack by Environment

| Category | Local (Docker) | Production (Supabase) |
|-----|--------------|-------------------|
| PostgreSQL | ParadeDB (Docker) | Supabase PostgreSQL |
| Vector Search | pgvector (Built-in) | pgvector (Extension) |
| Full-text Search | ParadeDB BM25 | PGroonga |
| Redis | redis:7-alpine | Upstash / ElastiCache |
| Port (PostgreSQL) | 5435 | 6543 (Supavisor) |

---

## 2. Local Docker Environment

### 2.1 Prerequisites

- Docker Desktop installed
- Docker Compose v2.x
- Python ≥3.12
- uv (Python package manager)

### 2.2 Docker Compose Configuration

**File Location:** `docker-compose.yml`

```yaml
version: '3.8'

services:
  postgres:
    image: paradedb/paradedb:latest
    container_name: game_db
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: game_db
      PGDATA: /var/lib/postgresql/data
    ports:
      - "5435:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

  redis:
    image: redis:7-alpine
    container_name: game_redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes

volumes:
  postgres_data:
  redis_data:
```

### 2.3 Why ParadeDB

| Feature | Standard PostgreSQL | ParadeDB |
|-----|----------------|----------|
| pgvector | Manual installation required | Built-in by default |
| Full-text Search | Limited (primarily English) | High-quality BM25-based |
| Korean Search | Requires separate setup | Built-in support |

> **ParadeDB** is an extension that provides Elasticsearch-grade Full-text Search directly inside PostgreSQL.

### 2.4 Run Commands

```bash
# 1. Start Docker containers
docker compose up -d

# 2. Check container status
docker compose ps

# 3. Check PostgreSQL logs
docker compose logs postgres

# 4. Check Redis logs
docker compose logs redis

# 5. Stop containers
docker compose down

# 6. Remove containers including volumes (reset data)
docker compose down -v
```

### 2.5 Database Connection

```bash
# Connect via psql inside the Docker container
docker exec -it game_db psql -U postgres -d game_db

# Connect with an external client
psql -h localhost -p 5435 -U postgres -d game_db
```

### 2.6 Environment Variable Setup (Local)

```bash
# Create .env file
cp .env.example .env
```

**`.env` configuration for the local environment:**

```bash
# PostgreSQL (Local Docker)
DATABASE_URL=postgresql://postgres:password@localhost:5435/game_db

# Redis (Local Docker)
REDIS_URL=redis://localhost:6379/0

# LLM API Keys
OPENAI_API_KEY=sk-proj-your-key
XAI_API_KEY=xai-your-key
```

### 2.7 Initial Data Seeding

When the Docker container starts, `init.sql` runs automatically. If additional data seeding is needed:

```bash
# Seed scenario data
uv run python src/scripts/seed_scenarios.py
```

### 2.8 Creating BM25 Indexes (Optional)

Create Full-text Search indexes after seeding data:

```sql
-- Heroine scenarios BM25 index
CALL paradedb.create_bm25(
    index_name => 'heroine_scenarios_bm25',
    table_name => 'heroine_scenarios',
    key_field => 'id',
    text_fields => paradedb.field('content') || paradedb.field('title')
);

-- Great Sage scenarios BM25 index
CALL paradedb.create_bm25(
    index_name => 'sage_scenarios_bm25',
    table_name => 'sage_scenarios',
    key_field => 'id',
    text_fields => paradedb.field('content') || paradedb.field('title')
);
```

---

## 3. Supabase Production Deployment

### 3.1 Creating a Supabase Project

1. Create a new project in the [Supabase Dashboard](https://supabase.com/dashboard)
2. Region: `Northeast Asia (ap-northeast-1)` recommended (for Korea)
3. Store your Database Password securely

### 3.2 Enabling Required Extensions

Enable the following extensions in Supabase Dashboard → Database → Extensions:

| Extension | Purpose | How to Enable |
|-----|------|------------|
| **vector** | pgvector vector search | Search and Enable in Dashboard |
| **pgroonga** | Korean Full-text Search | Search and Enable in Dashboard |

```sql
-- Verify in SQL Editor
SELECT * FROM pg_extension WHERE extname IN ('vector', 'pgroonga');
```

### 3.3 Checking the Connection String

Supabase Dashboard → Settings → Database → Connection string

**Two connection methods:**

| Method | Port | Purpose | Recommended For |
|-----|------|------|-----|
| Direct | 5432 | Direct connection (migrations) | Initial setup |
| **Supavisor** | 6543 | Connection pooling | **Production** |

```bash
# Production environment variable (using Supavisor)
DATABASE_URL=postgresql://postgres.[ref]:[password]@aws-0-ap-northeast-1.pooler.supabase.com:6543/postgres
```

### 3.4 Creating Tables

Run the following schemas in order in the Supabase SQL Editor:

#### 3.4.1 Core Tables (`init.sql`)

```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Session checkpoints
CREATE TABLE IF NOT EXISTS session_checkpoints (
    id SERIAL PRIMARY KEY,
    player_id TEXT NOT NULL,
    npc_id INT NOT NULL,
    conversation JSONB,
    summary_list JSONB DEFAULT '[]'::jsonb,
    state JSONB,
    last_chat_at TIMESTAMPTZ DEFAULT NOW(),
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_checkpoint_player_npc 
ON session_checkpoints(player_id, npc_id);

-- Heroine scenarios
CREATE TABLE IF NOT EXISTS heroine_scenarios (
    id SERIAL PRIMARY KEY,
    heroine_id INT NOT NULL,
    memory_progress INT NOT NULL,
    title VARCHAR(200),
    content TEXT NOT NULL,
    content_embedding VECTOR(1536),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_heroine_scenarios_filter 
ON heroine_scenarios(heroine_id, memory_progress);

-- Great Sage scenarios
CREATE TABLE IF NOT EXISTS sage_scenarios (
    id SERIAL PRIMARY KEY,
    scenario_level INT NOT NULL,
    title VARCHAR(200),
    content TEXT NOT NULL,
    content_embedding VECTOR(1536),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_sage_level ON sage_scenarios(scenario_level);
```

#### 3.4.2 User Memory Table (`user_memory_schema.sql`)

```sql
-- Enable PGroonga extension
CREATE EXTENSION IF NOT EXISTS pgroonga;

-- Long-term memory table
CREATE TABLE user_memories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    player_id TEXT NOT NULL,
    heroine_id TEXT,
    speaker TEXT NOT NULL,
    subject TEXT NOT NULL,
    content TEXT NOT NULL,
    keywords TEXT[],
    content_type TEXT DEFAULT 'fact',
    embedding vector(1536),
    importance INT DEFAULT 5 CHECK (importance BETWEEN 1 AND 10),
    valid_at TIMESTAMPTZ DEFAULT NOW(),
    invalid_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create indexes
CREATE INDEX idx_user_memory_session 
ON user_memories (player_id, heroine_id, invalid_at);

CREATE INDEX idx_user_memory_vector 
ON user_memories USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

CREATE INDEX idx_user_memory_pgroonga 
ON user_memories USING pgroonga (content);

CREATE INDEX ix_memories_content_keywords_pgroonga 
ON user_memories USING pgroonga (content, keywords);
```

#### 3.4.3 Search Functions

```sql
-- Heroine scenarios vector search
CREATE OR REPLACE FUNCTION match_heroine_scenarios(
    query_embedding VECTOR(1536),
    p_heroine_id INT,
    p_max_progress INT,
    p_match_count INT
) RETURNS TABLE (id INT, content TEXT, memory_progress INT, similarity FLOAT)
LANGUAGE plpgsql AS $$
BEGIN
    RETURN QUERY
    SELECT 
        hs.id,
        hs.content,
        hs.memory_progress,
        1 - (hs.content_embedding <=> query_embedding) AS similarity
    FROM heroine_scenarios hs
    WHERE hs.heroine_id = p_heroine_id
      AND hs.memory_progress <= p_max_progress
    ORDER BY hs.content_embedding <=> query_embedding
    LIMIT p_match_count;
END;
$$;

-- Great Sage scenarios vector search
CREATE OR REPLACE FUNCTION match_sage_scenarios(
    query_embedding VECTOR(1536),
    p_max_level INT,
    p_match_count INT
) RETURNS TABLE (id INT, content TEXT, scenario_level INT, similarity FLOAT)
LANGUAGE plpgsql AS $$
BEGIN
    RETURN QUERY
    SELECT 
        ss.id,
        ss.content,
        ss.scenario_level,
        1 - (ss.content_embedding <=> query_embedding) AS similarity
    FROM sage_scenarios ss
    WHERE ss.scenario_level <= p_max_level
    ORDER BY ss.content_embedding <=> query_embedding
    LIMIT p_match_count;
END;
$$;
```

### 3.5 PGroonga Indexes (Supabase Only)

```sql
-- Scenario Full-text Search indexes
CREATE INDEX ix_heroine_content_pgroonga 
ON heroine_scenarios USING pgroonga(content);

CREATE INDEX ix_heroine_title_pgroonga 
ON heroine_scenarios USING pgroonga(title);

CREATE INDEX ix_sage_content_pgroonga 
ON sage_scenarios USING pgroonga(content);

CREATE INDEX ix_sage_title_pgroonga 
ON sage_scenarios USING pgroonga(title);
```

### 3.6 Environment Variable Setup (Production)

```bash
# Supabase PostgreSQL (Supavisor)
DATABASE_URL=postgresql://postgres.[ref]:[password]@aws-0-ap-northeast-1.pooler.supabase.com:6543/postgres

# Redis (Upstash example)
REDIS_URL=rediss://default:[password]@[host].upstash.io:6379

# LLM API Keys
OPENAI_API_KEY=sk-proj-your-key
XAI_API_KEY=xai-your-key

# LangFuse (optional)
LANGFUSE_SECRET_KEY=sk-lf-xxx
LANGFUSE_PUBLIC_KEY=pk-lf-xxx
LANGFUSE_HOST=https://us.cloud.langfuse.com
```

### 3.7 Backend Server Deployment Options

#### Option A: Google Cloud Run

```bash
# Dockerfile creation required
FROM python:3.12-slim

WORKDIR /app
COPY . .

RUN pip install uv
RUN uv sync

EXPOSE 8000
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
# Deploy to Cloud Run
gcloud run deploy npc-api \
  --source . \
  --region asia-northeast1 \
  --allow-unauthenticated
```

#### Option B: AWS EC2 / Lightsail

```bash
# Run directly on the server
nohup uv run uvicorn main:app --host 0.0.0.0 --port 8000 > uvicorn.log 2>&1 &
```

#### Option C: Railway / Render

- Auto-detected with just `pyproject.toml` and `main.py`
- Configure environment variables in the dashboard

---

## 4. Database Schema

### 4.1 Table List

| Table | Description | Primary Purpose |
|-------|------|----------|
| `session_checkpoints` | Session checkpoints | Persistent storage of conversation history |
| `heroine_scenarios` | Heroine scenarios | Memory unlock content |
| `sage_scenarios` | Great Sage scenarios | Worldview lore information |
| `user_memories` | Long-term memory | 4-factor hybrid search |
| `heroine_memory_unlock_stages` | Memory unlock stages | Content by progress stage |
| `romance_docs` | Romance documents | Per-heroine romance data |

### 4.2 Core Functions

| Function | Input | Output | Purpose |
|-----|------|------|------|
| `match_heroine_scenarios` | embedding, heroine_id, max_progress, count | id, content, similarity | Heroine scenario search |
| `match_sage_scenarios` | embedding, max_level, count | id, content, similarity | Great Sage scenario search |
| `search_user_memories_hybrid` | player_id, heroine_id, query, embedding | Memory list + scores | 4-factor hybrid search |
| `find_similar_memory` | player_id, heroine_id, embedding | Similar memories | Duplicate detection |

---

## 5. Environment Differences

### 5.1 Full-text Search Differences

| Environment | Engine | Index Creation | Query Syntax |
|-----|------|-----------|----------|
| **Local (ParadeDB)** | BM25 | `CALL paradedb.create_bm25(...)` | `@@@ 'query'` |
| **Supabase** | PGroonga | `USING pgroonga(column)` | `&@~ 'query'` |

### 5.2 Conditional Code Handling

The current codebase is written targeting PGroonga. To use ParadeDB BM25 locally, query modifications are required.

```python
# PGroonga query in user_memory_schema.sql
WHERE m.content &@~ p_query_text OR m.keywords &@ p_query_text

# ParadeDB BM25 query (for local use, if needed)
WHERE m.content @@@ p_query_text
```

### 5.3 Connection Ports

| Environment | PostgreSQL Port | Redis Port |
|-----|----------------|------------|
| Local Docker | 5435 | 6379 |
| Supabase (Direct) | 5432 | - |
| Supabase (Supavisor) | 6543 | - |
| Upstash Redis | 6379 (TLS) | - |

---

## 6. Troubleshooting

### 6.1 Docker Issues

#### Container Startup Failure

```bash
# Check logs
docker compose logs postgres

# Check port conflicts
lsof -i :5435
lsof -i :6379

# Remove existing volumes and restart
docker compose down -v
docker compose up -d
```

#### init.sql Not Executed

```bash
# Cause: init.sql is ignored if the volume already contains data
# Solution: Remove volumes and restart
docker compose down -v
docker compose up -d
```

### 6.2 Supabase Issues

#### pgvector Extension Error

```sql
-- Check extension status
SELECT * FROM pg_extension WHERE extname = 'vector';

-- Enable manually (requires privileges)
CREATE EXTENSION IF NOT EXISTS vector;
```

#### PGroonga Index Creation Failure

```sql
-- Enable the extension first
CREATE EXTENSION IF NOT EXISTS pgroonga;

-- Then create the index
CREATE INDEX ... USING pgroonga(...);
```

#### Connection Timeout

```bash
# Using Supavisor (connection pooling) is recommended
# Direct connections have a concurrent connection limit
DATABASE_URL=...pooler.supabase.com:6543/postgres
```

### 6.3 General Issues

#### Environment Variables Not Loaded

```bash
# Verify .env file location (project root)
ls -la .env

# Verify in Python
python -c "from dotenv import load_dotenv; load_dotenv(); import os; print(os.getenv('DATABASE_URL'))"
```

#### Redis Connection Failure

```bash
# Check local Redis status
docker compose ps redis

# Connect via Redis CLI
docker exec -it game_redis redis-cli ping
# Response: PONG
```

---

## Appendix

### A. Command Summary

```bash
# === Local Development ===
# Start/stop Docker
docker compose up -d
docker compose down

# Run the server
uv run uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# === Database ===
# Connect to Docker PostgreSQL
docker exec -it game_db psql -U postgres -d game_db

# Seed scenarios
uv run python src/scripts/seed_scenarios.py

# === Testing ===
# NPC persona tests
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py -v
```

### B. File Structure

```
Memory_Labyrinth/
├── docker-compose.yml      # Docker Compose configuration
├── init.sql                # Initial DB schema
├── .env.example            # Environment variable template
├── .env                    # Actual environment variables (gitignore)
├── main.py                 # FastAPI entry point
├── src/
│   ├── db/
│   │   ├── config.py              # DB connection configuration
│   │   ├── user_memory_schema.sql # User Memory schema
│   │   └── ...
│   └── scripts/
│       └── seed_scenarios.py      # Data seeding
└── docs/
    ├── API_FLOW.md         # API documentation
    └── DOCKER.md           # This document
```

### C. Reference Links

- [ParadeDB Documentation](https://docs.paradedb.com/)
- [Supabase pgvector Guide](https://supabase.com/docs/guides/ai/vector-columns)
- [PGroonga Documentation](https://pgroonga.github.io/)
- [Upstash Redis](https://upstash.com/)
