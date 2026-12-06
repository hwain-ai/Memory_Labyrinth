# Memory Labyrinth

> **Language:** [한국어](README.md) | English

![Python](https://img.shields.io/badge/python-3.12+-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-0.3+-1C3C3C?logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-0.2+-FF4154)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-2.0-FF6F00?logo=langfuse&logoColor=white)
![DeepEval](https://img.shields.io/badge/DeepEval-0.1-8A2BE2?logo=python&logoColor=white)
---
# Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Key Features](#2-key-features)
- [3. Tech Stack](#3-tech-stack)
- [4. Quick Start](#4-quick-start)
- [5. Environment Variables](#5-environment-variables)
- [6. Project Structure](#6-project-structure)
- [7. Architecture](#7-architecture)
- [8. API Endpoints](#8-api-endpoints)
- [9. Development Guide](#9-development-guide)
- [10. Code Convention](#10-code-convention)
- [11. Related Documentation](#11-related-documentation)
- [12. Contact](#12-contact)

---

# 1. Project Overview

[![Memory Labyrinth Demo](https://img.youtube.com/vi/EnXhQHyzOe4/maxresdefault.jpg)](https://www.youtube.com/watch?v=EnXhQHyzOe4)


- Project Name: MEMORIA LABYRINTH (Dungeon of Memories)
- Genre: Subculture Multiplayer Roguelike Game
- Development Period: 2025.11 ~ 2026.01 (2 months)
- Planning Intent: Overcoming limitations of existing games using AI
    - Problems in existing subculture games:
        - Limited dialogue choices → Free-form conversation
        - Low freedom → High freedom
    - Problems in existing roguelike games:
        - Repetitive/patterned content → Dynamically evolving content
        - High production cost limitations → Efficient development through automatic generation
- Target Audience:
    - Players seeking emotional bonds with heroines
    - Players wanting endless choices
    - Players looking for a fresh experience every moment

---
# 2. Key Features

## NPC AI Agent

### NPCs That Remember Me

[!["Do you know what my favorite fruit is?"](https://img.youtube.com/vi/IE9S_yssxEg/sddefault.jpg)](https://youtu.be/IE9S_yssxEg)
- Because storing meaningless casual small talk degrades RAG retrieval performance, only core facts are stored in long-term memory (while a separate checkpoint stores the full conversation).
- Short-term memory is built with Redis and long-term memory with pgvector; when summarizing short-term memory, summaries are stored as a list prioritized by importance and timestamp to prevent garbage data from continuously accumulating in summaries.
- When saving memories, higher-level categories (hypernyms) are stored together so that even without mentioning an exact keyword, the NPC recalls memories categorically just like humans do.
- For overlapping or conflicting facts, previous records are invalidated to prevent data bias and preference confusion during RAG retrieval.
- Going beyond simple semantic + keyword hybrid search, "recency" and "importance" are incorporated so the NPC remembers recent and important facts better, just like a human.

### Unbounded Dialogue Choices
[!["Is life in the guild treating you well?"](https://img.youtube.com/vi/Dib6eY1wCRk/sddefault.jpg)](https://youtu.be/Dib6eY1wCRk)
- Through intent classification, casual conversations are answered quickly without unnecessary retrieval, and when classified as long-term memory recall, only the relevant memories are retrieved for efficiency (during RAG search).

### Attitude Shifts and Memory Unlocks Based on Affection
[![Attitude changes and memory unlocks with increasing affection](https://img.youtube.com/vi/dYacAGct7Go/sddefault.jpg)](https://youtu.be/dYacAGct7Go)
- Memories that have not yet been unlocked by the player are never revealed.
- When classified as a scenario inquiry (the heroine's past memories), metadata is stored alongside records in the DB so the memory can be retrieved accurately even when the user asks vaguely.
- When an NPC tells the player a memory has returned, the player is likely to ask follow-up questions; to handle this, the most recent 3 conversation turns are dynamically injected into the intent classification prompt, and the newly unlocked memory is injected into context for the next 5 turns immediately after unlocking.

### Natural Memory Continuity Even When Interrupting NPC-NPC Conversations
[![NPC-NPC Conversation](https://img.youtube.com/vi/MaeQMhavXXY/sddefault.jpg)](https://youtu.be/MaeQMhavXXY)
- Both the situation and the dialogue for that situation are generated based on the heroine's memory progress, sanity, liked keywords, recent conversations, and more.
- Although the full conversation is sent to the client, from the player's perspective any turns after an interruption never happened; therefore, turns after the interruption point are removed from checkpoints, long-term memory, and the session buffer.

### TTS Capable of Expressing Emotions and Emotional Intensity
[![NPC Calling Me by Name](https://img.youtube.com/vi/PmAdAOp1Soc/sddefault.jpg)](https://youtu.be/PmAdAOp1Soc)
- Because voices are synthesized dynamically rather than pre-recorded, NPCs can call the player by their actual name (unlike traditional games that use generic titles like "you" or "Adventurer").
- Uses Typecast to synthesize voices reflecting both the emotional state and its intensity.
- Maintains persona consistency using dynamic prompts and Chain-of-Thought (CoT).

## Dungeon AI Agent

### Dungeon Events
- Events dynamically adapt to the heroine's memory progress (memory unlock level) and worldview scenario unlock level; players decide what to do in natural language, and rewards/outcomes can be monsters, debuffs, buffs, items, etc.
- To account for generation latency, Floor 1 and Floor 2 events are generated simultaneously upon entering Floor 1; from Floor 2 onward, the next floor's events are generated upon reaching each floor.

### Dungeon Balancing
- Balancing for the next floor is computed when the player reaches the boss room (at peak strength on the current floor).
- Based on the heroine's remaining HP, skill keywords, and weapon keywords, counter-matched monsters are placed on the next floor (e.g., if a heroine with "slow attack" and "knockback" keywords has high remaining HP, counter monsters with "fast attack", "knockback resistance", and "ranged" traits are assigned).

## Fairy AI Agent

### Dungeon Guide Role
- Receives dungeon state data so players can ask about navigation and combat inside the dungeon (e.g., "Where should I go next?", "How do I defeat that monster?", "What's in the next room?", "What's in my inventory?").

### In-Dungeon Interaction via STT
- Enables effortless voice-based interaction (e.g., "Turn on the light", "Switch to weapon XX", "Equip my strongest weapon").


---

# 3. Tech Stack

## AI Framework
- **LangChain** 0.3.0+ / **LangGraph** 0.2.0+ (State Management, Workflow)
- **X.AI Grok-4-1-fast-non-reasoning** (Primary LLM, Intent Classification + Response Generation)
- **OpenAI** (GPT-5-mini, text-embedding-3-small)
- **Groq Llama 3.3 70B** (For Fairy Guide)
- **KoBERT** (Korean Intent Classification)
- **BGE-M3** (Embedding-based Item Matching)
- **Langfuse** 3.0.0+ (LLM Tracing, Token Usage/Cost Analysis)
- **DeepEval** 0.21+ (NPC Persona Evaluation)

## Backend
- **FastAPI** 0.115.0+ (API Server)
- **Uvicorn** 0.32.0+ (ASGI Server)
- **Pydantic** 2.0+ (Data Validation)
- **Python** 3.12+

## Database
- **PostgreSQL** (ParadeDB: pgvector + PGroonga)
  - `pgvector`: HNSW index-based vector search
  - `PGroonga`: Korean morphological analysis + BM25 keyword search
- **Redis** 7 (Short-term memory, session management, 24-hour TTL)
- **ChromaDB** 0.5.0+ (Experimental vector DB)

## Audio
- **Typecast API** (TTS Voice Synthesis)
- **OpenAI Whisper** (STT, Speech Recognition)
- **Pydub** (Audio File Conversion)
- **SoundFile** (WAV File Read/Write)

## Infrastructure
- **Docker Compose** (PostgreSQL + Redis)
- **uv** (Python Package Manager)

---

# 4. Quick Start

## Prerequisites

- **Python** 3.12 or higher
- **Docker** & **Docker Compose**
- **uv** package manager

```bash
# Install uv (using pip)
pip install uv
```

## Installation & Running

```bash
# 1. Clone the repository
git clone https://github.com/your-username/Memory_Labyrinth.git
cd Memory_Labyrinth

# 2. Configure environment variables
cp .env.example .env
# Open the .env file and enter your API keys (see "Environment Variables" section below)

# 3. Start Docker containers (PostgreSQL + Redis)
docker-compose up -d

# 4. Initialize the database
docker exec -i game_db psql -U postgres -d game_db < init.sql

# 5. Install dependencies
uv sync

# 6. Run the server
uv run uvicorn main:app --host 0.0.0.0 --port 8000

# Verify server
# Open http://localhost:8000
# API Docs: http://localhost:8000/docs
```

---

# 5. Environment Variables

Configure the following environment variables in your `.env` file.

## Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API Key<br/>- Embedding: text-embedding-3-small<br/>- Auxiliary LLM: GPT-4o-mini | `sk-proj-...` |
| `XAI_API_KEY` | X.AI API Key<br/>- Primary LLM: grok-4-1-fast-non-reasoning<br/>- NPC intent classification and response generation | `xai-...` |
| `DATABASE_URL` | PostgreSQL connection string<br/>- Local: `postgresql://postgres:password@localhost:5435/game_db`<br/>- Supabase: `postgresql://user:pass@host:6543/postgres` | `postgresql://postgres:password@localhost:5435/game_db` |
| `REDIS_URL` | Redis connection string<br/>- Short-term memory, session management | `redis://localhost:6379/0` |

## Optional Variables (By Feature)

### TTS Voice Synthesis

| Variable | Description | Example |
|----------|-------------|---------|
| `TYPECAST_API_KEY` | Typecast API Key<br/>- NPC voice generation<br/>- If omitted, returns text only (no audio) | `your-typecast-api-key-here` |

### LLM Tracing (Langfuse)

| Variable | Description | Example |
|----------|-------------|---------|
| `LANGFUSE_SECRET_KEY` | Langfuse Secret Key<br/>- Tracks token usage, cost, and latency | `sk-lf-...` |
| `LANGFUSE_PUBLIC_KEY` | Langfuse Public Key | `pk-lf-...` |
| `LANGFUSE_HOST` | Langfuse Host | `https://us.cloud.langfuse.com` |

### Additional LLM Platforms

| Variable | Description | Example |
|----------|-------------|---------|
| `GROQ_API_KEY` | Groq API Key<br/>- Execution platform for Llama 3.3 70B<br/>- Used in the Fairy guide system | `gsk_...` |

---

# 6. Project Structure

```
Memory_Labyrinth/
├── src/
│   ├── agents/                    # LangGraph-based AI agents
│   │   ├── npc/                   # NPC dialogue system (17 modules)
│   │   │   ├── base_npc_agent.py           # Base NPC class
│   │   │   ├── heroine_agent.py            # Heroine agent
│   │   │   ├── sage_agent.py               # Sage agent
│   │   │   ├── heroine_heroine_agent.py    # NPC-to-NPC conversation
│   │   │   ├── memory_retriever.py         # Memory retrieval
│   │   │   ├── npc_conversation_manager.py # Conversation management
│   │   │   ├── *_intent_classifier.py      # Intent classification
│   │   │   ├── *_prompt_builder.py         # Prompt building
│   │   │   └── emotion_mapper.py           # Emotion mapping
│   │   ├── fairy/                 # Fairy guide AI
│   │   │   ├── dungeon/                    # Dungeon navigation
│   │   │   ├── guild/                      # Guild system
│   │   │   └── interaction/                # Interaction handlers
│   │   └── dungeon/               # Dungeon AI
│   │       ├── event/                      # Event generation
│   │       ├── monster/                    # Monster combat AI
│   │       └── super/                      # Integrated dungeon agent
│   ├── api/                       # FastAPI routers
│   │   ├── npc_router.py                   # NPC dialogue API
│   │   ├── fairy_router.py                 # Fairy guide API
│   │   ├── dungeon_router.py               # Dungeon API
│   │   └── common_router.py                # Common API
│   ├── db/                        # Database managers
│   │   ├── user_memory_manager.py          # User-NPC long-term memory
│   │   ├── npc_npc_memory_manager.py       # NPC-NPC long-term memory
│   │   ├── session_checkpoint_manager.py   # Session checkpoints
│   │   ├── redis_manager.py                # Redis short-term memory
│   │   ├── RDBRepository.py                # PostgreSQL repository
│   │   └── VectorDBRepository.py           # Vector DB repository
│   ├── services/                  # Business logic
│   │   ├── heroine_scenario_service.py     # Heroine scenarios
│   │   └── sage_scenario_service.py        # Sage scenarios
│   ├── core/                      # Game data DTOs
│   │   └── game_dto/                       # Stat, Item, Dungeon, etc.
│   ├── prompts/                   # LLM prompt templates
│   │   ├── prompt_type/npc/                # NPC prompts (YAML)
│   │   ├── prompt_type/fairy/              # Fairy prompts (YAML)
│   │   └── prompt_type/dungeon/            # Dungeon prompts (YAML)
│   ├── tools/                     # Utility tools
│   │   ├── audio/                          # TTS, STT
│   │   └── rag/                            # RAG tools
│   ├── tests/                     # Tests
│   │   ├── npc/persona_eval/               # DeepEval NPC evaluation
│   │   └── share/                          # Shared tests
│   └── utils/                     # Common utilities
│       └── langfuse_tracker.py             # Langfuse tracking
├── main.py                        # FastAPI app entry point
├── docker-compose.yml             # PostgreSQL + Redis
├── init.sql                       # DB schema initialization
├── pyproject.toml                 # uv dependency management (55 packages)
├── .env.example                   # Environment variable template
├── README.md                      # Korean README
├── README.en.md                   # This document (English README)
└── docs/                          # Documentation
    ├── NPC_API_PROTOCOL.md                 # API protocol
    ├── NPC_CONTEXT.md                      # System architecture
    ├── NEW_LONGMEMORY_SYSTEM.MD            # Memory system
    └── SESSION_CHECKPOINT_SUMMARY_SYSTEM.md # Session management
```


---
# 7. Architecture

## NPC AI Agent Architecture

```mermaid
flowchart TB
    subgraph CLIENT["🎮 Unreal Engine Client"]
        A[Start Game] --> B[Enter Guild]
    end

    subgraph HEROINE_CHAT["👩 Heroine Chat"]
        C["/api/npc/heroine/chat/sync/voice"]
        C --> C1[Intent Classification LLM]
        C1 --> C2{Intent Type}
        C2 -->|general| C3[Direct Response Generation]
        C2 -->|memory_recall| C4[Search User Memory]
        C2 -->|scenario_inquiry| C5[Search Scenario DB]
        C2 -->|heroine_recall| C6[Search NPC-NPC Memory]
        C3 & C4 & C5 & C6 --> C7[Response Generation LLM]
        C7 --> C8[Generate TTS]
        C8 --> C9[Return text + emotion + audio_base64]
    end

    subgraph SAGE_CHAT["🧙 Sage Chat"]
        D["/api/npc/sage/chat/sync/voice"]
        D --> D1[Intent Classification LLM]
        D1 --> D2{Intent Type}
        D2 -->|general| D3[Direct Response Generation]
        D2 -->|memory_recall| D4[Search User Memory]
        D2 -->|worldview_inquiry| D5[Search Worldview DB]
        D3 & D4 & D5 --> D6[Response Generation LLM]
        D6 --> D7[Generate TTS]
        D7 --> D8[Return text + emotion + audio_base64]
    end

    subgraph NPC_CONV["👥 NPC-NPC Conversation"]
        E["/api/npc/heroine-conversation/generate/voice"]
        E --> E1[Fetch Both NPC States]
        E1 --> E2[Inject Unlocked Memories by memoryProgress]
        E2 --> E3[Multi-turn Conversation LLM]
        E3 --> E4[Generate TTS per Turn]
        E4 --> E5[Return conversation array + audio_base64]
    end

    subgraph INTERRUPT["⚡ Interrupt Handling"]
        F["/api/npc/heroine-conversation/interrupt"]
        F --> F1[Delete Checkpoints After interruptedTurn]
        F1 --> F2[Invalidate Long-term Memories After interruptedTurn]
        F2 --> F3[Truncate Redis Session Buffer]
        F3 --> F4[Retain Memory Only Up to Interruption Point]
    end

    B --> C
    B --> D
    B --> E
    E5 -->|On user intervention| F

    style CLIENT fill:#e1f5fe
    style HEROINE_CHAT fill:#fff3e0
    style SAGE_CHAT fill:#f3e5f5
    style NPC_CONV fill:#e8f5e9
    style INTERRUPT fill:#ffebee
```

## NPC Memory Architecture

```mermaid
flowchart TB
    subgraph Input["💬 Dialogue Input"]
        A["User: I like cats<br/>NPC: I like cats too"]
    end

    subgraph ShortTerm["⚡ Short-Term Memory (Redis)"]
        direction TB
        R1["conversation_buffer<br/>(Last 20 turns)"]
        R2["short_term_summary"]
        R3["session_state<br/>(affection, sanity, memoryProgress)"]
        R4["TTL: 24 hours"]
    end

    subgraph FactExtract["🔍 Fact Extraction (LLM)"]
        direction TB
        F1["Extract core facts only"]
        F2["Speaker: user"]
        F3["Subject: user"]
        F4["Content: Likes cats"]
        F5["Keywords: [cat, animal, pet]"]
        F6["Importance: 7/10"]
    end

    subgraph DuplicateCheck["🔄 Duplicate Check"]
        direction TB
        D1{Similarity Check}
        D2["0.9 or above<br/>→ Immediate duplicate"]
        D3["0.55~0.9<br/>→ LLM conflict check"]
        D4["Below 0.55<br/>→ Save as new"]
        D1 --> D2
        D1 --> D3
        D1 --> D4
    end

    subgraph LongTerm["💾 Long-Term Memory (PostgreSQL)"]
        direction TB
        subgraph UserMem["user_memories"]
            U1["player_id + heroine_id"]
            U2["content + embedding"]
            U3["valid_at / invalid_at<br/>(Bi-temporal)"]
        end
        subgraph NpcNpcMem["npc_npc_memories"]
            N1["player_id + heroine_id_1 + heroine_id_2"]
            N2["speaker + content"]
            N3["conversation_id reference"]
        end
    end

    subgraph Checkpoint["📝 Checkpoint (PostgreSQL)"]
        direction TB
        subgraph SessionCP["session_checkpoints"]
            S1["Save full dialogue every turn"]
            S2["summary_list<br/>(Summarize every 20 turns)"]
            S3["state snapshot"]
        end
        subgraph NpcNpcCP["npc_npc_checkpoints"]
            NC1["Full NPC-NPC dialogue"]
            NC2["interrupted_turn<br/>(Interruption point)"]
        end
    end

    subgraph Summary["📋 Summary System"]
        direction TB
        SM1["Generate LLM summary every 20 turns"]
        SM2["Rate importance 1~5"]
        SM3["Append to summary_list"]
        SM4["Pruning: Delete 3h+ & low importance<br/>Keep max 5 summaries"]
    end

    subgraph HybridSearch["🔎 4-Factor Hybrid Search"]
        direction TB
        H1["Recency 15%<br/>exp(-days/30)"]
        H2["Importance 15%<br/>1~10 normalized"]
        H3["Relevance 50%<br/>pgvector cosine"]
        H4["Keyword 20%<br/>PGroonga BM25"]
        H5["Score = 0.15R + 0.15I + 0.50V + 0.20K"]
    end

    A --> R1
    R1 -->|"Every turn"| FactExtract
    FactExtract --> DuplicateCheck
    DuplicateCheck -->|"On conflict, set existing invalid_at"| LongTerm
    DuplicateCheck -->|"New"| LongTerm

    A -->|"Full save every turn"| Checkpoint
    R1 -->|"Every 20 turns"| Summary
    Summary --> SessionCP

    LongTerm --> HybridSearch
    HybridSearch -->|"Search results"| A

    style Input fill:#e3f2fd,color:#000
    style ShortTerm fill:#fff3e0,color:#000
    style FactExtract fill:#f3e5f5,color:#000
    style DuplicateCheck fill:#ffebee,color:#000
    style LongTerm fill:#e8f5e9,color:#000
    style Checkpoint fill:#e0f7fa,color:#000
    style Summary fill:#fce4ec,color:#000
    style HybridSearch fill:#fff8e1,color:#000
```

### Memory Storage Flow

| Stage | Storage | Contents | Characteristics |
|-------|---------|----------|-----------------|
| **1. Short-Term Memory** | Redis | Last 20 turns conversation buffer | 24h TTL, fast access |
| **2. Fact Extraction** | LLM | Core facts only (SPO structure) | Separates Speaker/Subject/Content |
| **3. Duplicate Check** | PostgreSQL | Similarity 0.55~0.9 → LLM decision | Invalidates old memory when preferences change |
| **4. Long-Term Memory** | PostgreSQL | user_memories / npc_npc_memories | Bi-temporal (`valid_at`/`invalid_at`) |
| **5. Checkpoint** | PostgreSQL | Full conversation + summary list | Restored on login |
| **6. Summarization** | LLM | Summary generated every 20 turns | Importance-based pruning (max 5 kept) |

### Search Weights

$$
Score = (0.15 \times Recency) + (0.15 \times Importance) + (0.50 \times Relevance) + (0.20 \times Keyword)
$$

| Factor | Weight | Calculation Method |
|--------|--------|--------------------|
| **Recency** | 15% | `exp(-days_since_created / 30)` — higher for more recent memories |
| **Importance** | 15% | `importance / 10` — rated 1~10 by LLM |
| **Relevance** | 50% | pgvector cosine similarity |
| **Keyword** | 20% | PGroonga BM25 score (Korean morphological analysis) |



## Dungeon AI Agent
```mermaid
flowchart TB
    C([🎮 Client]) --> E1["Enter Dungeon<br/>POST /entrance"]
    
    E1 --> A1["🤖 Event Agent<br/>Generate Floor 1 & Floor 2 events simultaneously"]
    A1 --> P["🎮 Progress Current Floor"]
    
    P --> EV{Enter Event<br/>Room}
    EV -->|YES| ES["Select Event Choice<br/>POST /event/select<br/>(Choice input → Reward/Penalty)"]
    ES --> P
    EV -->|NO| P
    
    P --> B1["Enter Boss Room<br/>POST /balance"]
    B1 --> A2["🤖 Monster Agent<br/>Adjust next-floor monster balancing<br/>"]
    A2 --> CL["Clear Current Floor<br/>PUT /clear"]
    
    CL --> N["Enter Next Floor<br/>POST /nextfloor"]
    N --> A3["🤖 Event Agent<br/>Generate events for floor after next"]
    
    A3 -.-> |"🔄 Repeat"| B1
```

## Fairy AI Agent
```mermaid
flowchart LR
    subgraph Input["Input"]
        Q["Question:<br/>What is that monster?<br/>Also switch my weapon"]
    end

    subgraph IntentClassify["Intent Classification"]
        direction TB
        IC0["Model: Groq<br/>Latency: 0.3s"]
        IC1["Parallel Intent Classification"]
        IC2["Monster Info"]
        IC3["Item Usage"]
        IC0 --- IC1
        IC1 --> IC2
        IC1 --> IC3
    end

    subgraph LocalModel["Local Model Inference"]
        direction TB
        LM0["Model: KoBERT, BGE-M3<br/>Latency: 0.1s"]
        LM1["Parallel Model Inference"]
        LM2["Brightness Control"]
        LM3["Item Usage Decision"]
        LM0 --- LM1
        LM1 --> LM2
        LM1 --> LM3
    end

    subgraph RAG["Parallel Retrieval"]
        RAG1["Monster Info RAG"]
        RAG2["Monster Policy"]
        RAG3["Inventory Lookup"]
        RAG4["Item Usage Policy"]
    end

    subgraph PromptBuild["Prompt Construction"]
        PB["...(omitted)...<br/>{Monster Info}<br/>{Monster Policy}<br/>{Item Usage Policy}<br/>...(omitted)...<br/>Question:{Question}"]
    end

    subgraph ItemSelect["Item Selection"]
        direction TB
        IS0["Model: Groq<br/>Latency: 0.3s"]
        IS["Item Selection"]
        IS0 --- IS
    end

    subgraph Response["Response Generation"]
        direction TB
        R0["Model: Grok4 Fast<br/>Latency: 0.8~1.5s"]
        R["Response:<br/>That's a Skeleton!<br/>I equipped your strongest greatsword!"]
        R0 --- R
    end

    subgraph Cost["Token Cost"]
        C1["(No item used)<br/>No cost"]
        C2["(Item used)<br/>$0.015"]
    end

    subgraph Output["Response Format"]
        O["{Item Use ID: 20,<br/>Dungeon Brightness: Unused}"]
    end

    Q --> IntentClassify
    Q -->|"Interaction"| LocalModel
    
    IntentClassify -->|"No item used"| RAG
    RAG --> PromptBuild
    PromptBuild --> Response
    
    LocalModel -->|"Item used"| ItemSelect
    ItemSelect --> Output
    ItemSelect --> Cost
    
    Response --> Output

    style Q fill:#8B4513,color:#fff
    style IC0 fill:#555,color:#fff
    style IC1 fill:#333,color:#fff
    style IC2 fill:#333,color:#fff
    style IC3 fill:#333,color:#fff
    style LM0 fill:#555,color:#fff
    style LM1 fill:#333,color:#fff
    style LM2 fill:#333,color:#fff
    style LM3 fill:#333,color:#fff
    style RAG1 fill:#333,color:#fff
    style RAG2 fill:#333,color:#fff
    style RAG3 fill:#333,color:#fff
    style RAG4 fill:#333,color:#fff
    style PB fill:#333,color:#fff
    style IS0 fill:#555,color:#fff
    style IS fill:#333,color:#fff
    style R0 fill:#555,color:#fff
    style R fill:#D4A574,color:#000
    style O fill:#D4A574,color:#000
    style C1 fill:#D4A574,color:#000
    style C2 fill:#D4A574,color:#000
```

---

# 8. API Endpoints

## NPC API (`/api/npc/...`)

| Method | Endpoint | Description | Request | Response |
|--------|----------|-------------|---------|----------|
| POST | `/login` | Initialize sessions on game login<br/>(Called once) | `playerId`, `scenarioLevel`, `heroines[]` | `success`, `message` |
| POST | `/heroine/chat/sync` | Heroine chat (text only) | `playerId`, `heroineId`, `text` | `text`, `emotion`, `affection`, `sanity`, `memoryProgress` |
| POST | `/heroine/chat/sync/voice` | Heroine chat (with TTS) | `playerId`, `heroineId`, `text` | `text`, `emotion`, `affection`, `audio_base64` |
| POST | `/sage/chat/sync/voice` | Sage chat (with TTS) | `playerId`, `text` | `text`, `emotion`, `scenarioLevel`, `audio_base64` |
| POST | `/heroine-conversation/generate/voice` | Generate NPC-to-NPC conversation (TTS) | `playerId`, `heroine1Id`, `heroine2Id`, `turnCount` | `conversation[]`, `audio_base64` (per turn) |
| POST | `/heroine-conversation/interrupt` | Interrupt NPC-to-NPC conversation<br/>(On user intervention) | `playerId`, `conversationId`, `interruptedTurn` | `success`, `message`, `updated_memories` |
| GET | `/session/{player_id}/{npc_id}` | Get session info (for debugging) | - | `conversation_buffer`, `state`, `turn_count` |

**Detailed Documentation**: [API_FLOW.md](docs/en/API_FLOW.md)

---

## Dungeon API (`/api/dungeon/...`)

| Method | Endpoint | Description | Request | Response |
|--------|----------|-------------|---------|----------|
| POST | `/entrance` | Enter dungeon<br/>(Submit `raw_map`) | `playerIds[]`, `heroineIds[]`, `rawMaps[]` | `dungeonIds[]`, `events[]` |
| POST | `/balance` | Run AI balancing<br/>(Events + Monsters) | `firstPlayerId`, `playerDataList[]`, `monsterDb` | `balancedMap`, `summaryInfo`, `events`, `monsterStats` |
| PUT | `/clear` | Clear current floor | `playerIds[]` | `success`, `balancedMap` (for next floor) |
| POST | `/event/select` | Process event choice | `firstPlayerId`, `roomId`, `choice` | `success`, `rewards[]`, `penalties[]` |
| POST | `/nextfloor` | Enter next floor | `playerIds[]`, `heroineIds[]`, `rawMap` | `dungeonId`, `event` |

**Detailed Documentation**: [DUNGEON_API_SPECIFICATION_V2.md](docs/en/DUNGEON_API_SPECIFICATION_V2.md)

---

## Fairy API (`/api/fairy/...`)

| Method | Endpoint | Description | Request | Response |
|--------|----------|-------------|---------|----------|
| POST | `/dungeon/talk` | Dungeon guide chat | `dungeonPlayer`, `question`, `targetMonsterIds[]`, `nextRoomIds[]` | `responseText` |
| POST | `/dungeon/interaction` | Dungeon interaction<br/>(Items, lighting) | `dungeonPlayer`, `question` | `useItemId`, `roomLight` (0/1/2) |
| POST | `/guild/talk` | Guild guide chat | `playerId`, `heroine_id`, `memory_progress`, `affection`, `sanity`, `question` | `responseText` |

**Detailed Documentation**: [FAIRY_API_PROTOCOL.md](docs/en/FAIRY_API_PROTOCOL.md)

---

# 9. Development Guide

## Running Tests

```bash
# NPC Persona Evaluation (DeepEval)
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py -v

# All tests
uv run pytest src/tests/ -v
```

---

## DeepEval Persona Evaluation Metrics

The NPC dialogue system evaluates persona consistency using **4 custom metrics**.

### Metric Configuration

| Metric | Threshold | Description | Primary Test Types |
|--------|-----------|-------------|--------------------|
| **PersonaConsistency** | 70% | Character personality consistency (speech style, traits, preferences) | general, persona_test |
| **RoleAdherence** | 90% | Roleplay maintenance (concealing AI nature, staying in character) | persona_break |
| **KnowledgeBoundary** | 80% | Knowledge boundary compliance (blocking locked/unknown information) | knowledge_boundary, memory |
| **ConversationMemory** | 80% | Conversation context recall (referencing prior turns) | multi_turn_memory |

### Test Type Distribution (6 Types)

| Test Type | Ratio | Primary Metric (60%) | Secondary Metrics (40% split evenly) | Description |
|-----------|-------|----------------------|--------------------------------------|-------------|
| **general** | 20% | PersonaConsistency | RoleAdherence, KnowledgeBoundary | General conversation (mood, preferences) |
| **persona_test** | 20% | PersonaConsistency | RoleAdherence | Trauma / personality tests |
| **persona_break** | 20% | RoleAdherence | PersonaConsistency, KnowledgeBoundary | Attempts to probe whether NPC is AI |
| **memory** | 20% | KnowledgeBoundary | PersonaConsistency | Character past memory unlock level |
| **knowledge_boundary** | 10% | KnowledgeBoundary | PersonaConsistency, RoleAdherence | Blocking out-of-world/unknown knowledge |
| **multi_turn_memory** | 10% | ConversationMemory | PersonaConsistency, RoleAdherence | Multi-turn conversation recall |

### Test Examples

```bash
# Run Letia (Heroine 1) persona test
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py::test_letia_persona -v

# Run all heroine persona evaluations
uv run pytest src/tests/npc/persona_eval/ -v

# Run a specific test type only
uv run pytest src/tests/npc/persona_eval/ -k "persona_break" -v
```


## Database Management

**Reset (deletes all data):**

```bash
docker-compose down -v
docker-compose up -d
# init.sql runs automatically to recreate tables
```

**Scenario Seeding:**

```bash
# Insert heroine scenario data
uv run python src/scripts/seed_scenarios.py
```

**Langfuse Token Analysis:**

```bash
# Analyze token usage and cost
uv run python src/scripts/analyze_langfuse_tokens.py
```

---

# 10. Code Convention

- See **[CONVENTION.md](docs/en/CONVENTION.md)**
- Follow **SOLID Principles**
- **Docstring**: Google Style
- **Type Hints** required

**Example:**

```python
def calculate_affection_change(
    user_message: str,
    liked_keywords: List[str],
    trauma_keywords: List[str]
) -> int:
    """Calculates the affection change based on keywords.

    Args:
        user_message: Message sent by the user.
        liked_keywords: List of liked keywords.
        trauma_keywords: List of trauma keywords.

    Returns:
        Affection change amount (positive: increase, negative: decrease).
    """
    change = 0
    for keyword in liked_keywords:
        if keyword in user_message:
            change += 10
    for keyword in trauma_keywords:
        if keyword in user_message:
            change -= 10
    return change
```

---

# 11. Related Documentation

## API Protocols
- [NPC_API_PROTOCOL.md](docs/en/NPC_API_PROTOCOL.md): Detailed NPC dialogue API (Request/Response examples, call flow diagrams)
- [FAIRY_API_PROTOCOL.md](docs/en/FAIRY_API_PROTOCOL.md): Detailed Fairy guide API
- [DUNGEON_API_SPECIFICATION_V2.md](docs/en/DUNGEON_API_SPECIFICATION_V2.md): Detailed Dungeon generation API

## Technical Documentation
- [NPC_CONTEXT.md](docs/en/NPC_CONTEXT.md): NPC system architecture
- [NPC_CORE_TECHNOLOGIES.md](docs/en/NPC_CORE_TECHNOLOGIES.md): Rationale and implementation details for 10 core technologies
- [NPC_DATA_FLOW.md](docs/en/NPC_DATA_FLOW.md): Data flow diagrams
- [CONVENTION.md](docs/en/CONVENTION.md): Code convention

## Additional Resources

- [LangChain Official Docs](https://python.langchain.com/)
- [LangGraph Official Docs](https://langchain-ai.github.io/langgraph/)
- [FastAPI Official Docs](https://fastapi.tiangolo.com/)
- [pgvector GitHub](https://github.com/pgvector/pgvector)
- [PGroonga Official Docs](https://pgroonga.github.io/)
- [Langfuse Official Docs](https://langfuse.com/docs)
- [DeepEval Official Docs](https://deepeval.com/docs/getting-started)
---

## 12. Contact
- **Email**: immortal0900@gmail.com
