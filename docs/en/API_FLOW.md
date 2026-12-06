# NPC System API & Data Flow Documentation

> **Language:** [한국어](../API_FLOW.md) | English

> Last Updated: 2026-02-03
> Base URL: `http://localhost:8000`

---

## Table of Contents

1. [Overview](#1-overview)
2. [API Endpoints](#2-api-endpoints)
3. [Data](#3-data)
4. [Flow Diagrams](#4-flow-diagrams)
5. [DeepEval Evaluation System](#5-deepeval-evaluation-system)
6. [LangFuse Token Tracking](#6-langfuse-token-tracking)
7. [Error Handling](#7-error-handling)
8. [Appendix](#8-appendix)

---

<!-- SECTION:OVERVIEW:START -->
## 1. Overview

### 1.1 System Architecture

```mermaid
flowchart TB
    subgraph Client["Client (Unreal Engine)"]
        A[Game Client]
    end
    
    subgraph Backend["Backend Server (FastAPI)"]
        B[NPC API Router]
        C[NPC Agents]
        D[Memory Retriever]
        E[Session Manager]
    end
    
    subgraph Cache["Session Cache"]
        F[(Redis)]
    end
    
    subgraph Database["Long-term Storage"]
        G[(PostgreSQL<br/>pgvector + PGroonga)]
    end
    
    subgraph External["External Services"]
        H[X.AI Grok<br/>LLM]
        I[OpenAI<br/>Embedding]
        J[Typecast<br/>TTS]
        K[LangFuse<br/>Tracking]
    end
    
    subgraph Evaluation["Quality Assurance"]
        L[DeepEval<br/>Persona Test]
    end
    
    A <-->|REST API| B
    B --> C
    C --> D
    C --> E
    E <--> F
    D <--> G
    C <--> H
    D <--> I
    C <--> J
    C -.->|Token Tracking| K
    L -.->|Evaluation| B
    
    style A fill:#e3f2fd,color:#000
    style B fill:#fff3e0,color:#000
    style C fill:#fff3e0,color:#000
    style F fill:#ffecb3,color:#000
    style G fill:#e8f5e9,color:#000
    style H fill:#f3e5f5,color:#000
    style K fill:#fce4ec,color:#000
    style L fill:#e0f2f1,color:#000
```

### 1.2 Tech Stack

| Category | Technology | Version |
|-----|------|-----|
| Language | Python | ≥3.12 |
| Framework | FastAPI | ≥0.115.0 |
| LLM Framework | LangChain + LangGraph | ≥0.3.0 |
| Database | PostgreSQL (ParadeDB) | latest |
| Vector Search | pgvector | <0.4 |
| Full-text Search | PGroonga | latest |
| Cache | Redis | 7-alpine |
| Embedding | OpenAI text-embedding-3-small | - |
| Main LLM | X.AI Grok (grok-4-1-fast) | - |
| TTS | Typecast | - |
| Observability | LangFuse | ≥3.0.0 |
| Evaluation | DeepEval | ≥0.21.0 |

### 1.3 External Services

| Service | Purpose | Environment Variable |
|-------|------|---------|
| X.AI (Grok) | Primary LLM - intent classification, response generation | `XAI_API_KEY` |
| OpenAI | Embedding generation (text-embedding-3-small) | `OPENAI_API_KEY` |
| Typecast | NPC voice synthesis (TTS) | `TYPECAST_API_KEY` |
| LangFuse | LLM token/cost/latency tracking | `LANGFUSE_SECRET_KEY`, `LANGFUSE_PUBLIC_KEY` |

### 1.4 Port Information

| Service | Port | Description |
|-------|------|------|
| API Server | 8000 | FastAPI main API |
| PostgreSQL | 5435 | DB connection (host → container 5432) |
| Redis | 6379 | Session cache |
<!-- SECTION:OVERVIEW:END -->

---

<!-- SECTION:API:START -->
## 2. API Endpoints

> **Legend**: 🟢 GET | 🟡 POST | 🔵 PUT | 🟣 PATCH | 🔴 DELETE

### 2.1 Summary Table

<!-- API:SUMMARY:START -->
| Method | Endpoint | Description |
|-------|-----------|------|
| 🟡 POST | `/api/npc/login` | Game login and session initialization |
| 🟡 POST | `/api/npc/heroine/chat/sync` | Heroine conversation (text) |
| 🟡 POST | `/api/npc/heroine/chat/sync/voice` | Heroine conversation (with voice) |
| 🟡 POST | `/api/npc/sage/chat/sync` | Great Sage conversation (text) |
| 🟡 POST | `/api/npc/sage/chat/sync/voice` | Great Sage conversation (with voice) |
| 🟡 POST | `/api/npc/heroine-conversation/generate` | Generate heroine-to-heroine conversation |
| 🟡 POST | `/api/npc/heroine-conversation/generate/voice` | Generate heroine-to-heroine conversation (voice) |
| 🟢 GET | `/api/npc/heroine-conversation` | Retrieve heroine-to-heroine conversation history |
| 🟡 POST | `/api/npc/heroine-conversation/interrupt` | Interrupt heroine-to-heroine conversation |
| 🟡 POST | `/api/npc/guild/enter` | Enter guild (start NPC conversations) |
| 🟡 POST | `/api/npc/guild/leave` | Leave guild (stop NPC conversations) |
| 🟢 GET | `/api/npc/guild/status/{player_id}` | Query guild status |
| 🟢 GET | `/api/npc/session/{player_id}/{npc_id}` | Query session details (debug) |
| 🟢 GET | `/api/npc/npc-conversation/active/{player_id}` | Query active NPC conversation |
<!-- API:SUMMARY:END -->

### 2.2 Detailed API

<!-- API:DETAIL:START -->

---

#### 🟡 POST `/api/npc/login`

> Initialize sessions and restore checkpoints on game login

**Flow:**

```mermaid
flowchart TD
    A[Client Login Request] --> B[API Server]
    B --> C[Load Checkpoint<br/>PostgreSQL]
    C --> D[Restore Conversation Buffer]
    D --> E[Save Redis Session]
    E --> F{All Heroines Processed?}
    F -->|No| C
    F -->|Yes| G[Process Great Sage Session]
    G --> H[200 OK]
    
    style A fill:#e3f2fd,color:#000
    style H fill:#c8e6c9,color:#000
```

**Request:**

```json
{
    "playerId": "player_001",
    "scenarioLevel": 1,
    "heroines": [
        {
            "heroineId": 1,
            "affection": 30,
            "memoryProgress": 10,
            "sanity": 100
        },
        {
            "heroineId": 2,
            "affection": 20,
            "memoryProgress": 0,
            "sanity": 100
        }
    ]
}
```

| Field | Type | Required | Description | Constraints |
|-----|------|-----|------|---------|
| playerId | string | O | Unique player ID | - |
| scenarioLevel | int | O | Scenario progression level | 1-10 |
| heroines | array | O | Heroine state array | - |
| heroines[].heroineId | int | O | Heroine ID | 1, 2, 3 |
| heroines[].affection | int | O | Affection | 0-100 |
| heroines[].memoryProgress | int | O | Memory progress | 0-100 |
| heroines[].sanity | int | O | Sanity | 0-100 |

**Response (200 OK):**

```json
{
    "success": true,
    "message": "Session initialization complete"
}
```

**Internal Processing:**

1. Load PostgreSQL checkpoint for each heroine
2. Restore conversation buffer (last 20 turns)
3. Save state to Redis session
4. Process Great Sage (Sage) session in the same manner

---

#### 🟡 POST `/api/npc/heroine/chat/sync`

> Chat with a heroine (non-streaming, text only)

**Flow:**

```mermaid
flowchart TD
    A[Client Message] --> B[API Server]
    B --> C{Heroine in<br/>NPC Conversation?}
    C -->|Yes| D[Handle Interrupt]
    C -->|No| E[Load Redis Session]
    D --> E
    E --> F[LangGraph Pipeline]
    
    subgraph Pipeline["LangGraph Pipeline"]
        F --> G[Intent Classification]
        G --> H[Memory Retrieval]
        H --> I[Prompt Generation]
        I --> J[LLM Response Generation]
        J --> K[Emotion Mapping]
        K --> L[State Update]
    end
    
    L --> M[Save Checkpoint<br/>Background]
    M --> N[200 OK]
    
    style A fill:#e3f2fd,color:#000
    style N fill:#c8e6c9,color:#000
    style Pipeline fill:#fff8e1,color:#000
```

**Request:**

```json
{
    "playerId": "player_001",
    "heroineId": 1,
    "text": "Hi, Letia. How are you feeling today?"
}
```

| Field | Type | Required | Description | Constraints |
|-----|------|-----|------|---------|
| playerId | string | O | Player ID | - |
| heroineId | int | O | Heroine ID | 1=Letia, 2=Lupames, 3=Roco |
| text | string | O | User message | - |

**Response (200 OK):**

```json
{
    "text": "...Yes, I'm fine. And you?",
    "emotion": 2,
    "affection": 35,
    "sanity": 100,
    "memoryProgress": 10
}
```

| Field | Type | Description |
|-----|------|------|
| text | string | NPC response text |
| emotion | int | Emotion code (0-8) |
| affection | int | Current affection (0-100) |
| sanity | int | Current sanity (0-100) |
| memoryProgress | int | Memory progress (0-100) |

**Emotion Code Mapping:**

| Code | Emotion | Description |
|-----|------|------|
| 0 | neutral | Neutral |
| 1 | happy | Joy / Happiness |
| 2 | sad | Sadness |
| 3 | angry | Anger |
| 4 | fear | Fear |
| 5 | surprise | Surprise |
| 6 | disgust | Disgust |
| 7 | shy | Shyness |
| 8 | love | Love |

---

#### 🟡 POST `/api/npc/heroine/chat/sync/voice`

> Chat with a heroine (with voice)

**Request:** Same as `/heroine/chat/sync`

**Response (200 OK):**

```json
{
    "text": "...Yes, I'm fine. And you?",
    "emotion": 2,
    "emotion_intensity": 0.8,
    "affection": 35,
    "sanity": 100,
    "memoryProgress": 10,
    "audio_base64": "UklGRgAA..."
}
```

| Field | Type | Description |
|-----|------|------|
| emotion_intensity | float | Emotion intensity (0.0-1.0) |
| audio_base64 | string | Base64-encoded WAV audio |

---

#### 🟡 POST `/api/npc/sage/chat/sync`

> Chat with the Great Sage (Satra) (non-streaming)

**Request:**

```json
{
    "playerId": "player_001",
    "text": "I want to know about the secrets of this world."
}
```

| Field | Type | Required | Description |
|-----|------|-----|------|
| playerId | string | O | Player ID |
| text | string | O | User message |

**Response (200 OK):**

```json
{
    "text": "Intriguing. That means you are getting closer to the truth...",
    "emotion": 0,
    "scenarioLevel": 1,
    "infoRevealed": false
}
```

| Field | Type | Description |
|-----|------|------|
| text | string | Great Sage response |
| emotion | int | Emotion code |
| scenarioLevel | int | Current scenario level |
| infoRevealed | bool | Whether information was revealed |

---

#### 🟡 POST `/api/npc/sage/chat/sync/voice`

> Chat with the Great Sage (with voice)

**Response:** `/sage/chat/sync` + adds `emotion_intensity`, `audio_base64`

---

#### 🟡 POST `/api/npc/heroine-conversation/generate`

> Automatically generate a conversation between heroines (NPC-NPC)

**Request:**

```json
{
    "playerId": "player_001",
    "heroine1Id": 1,
    "heroine2Id": 2,
    "situation": "Eating lunch in the guild dining hall",
    "turnCount": 10
}
```

| Field | Type | Required | Description | Default |
|-----|------|-----|------|--------|
| playerId | string | O | Player ID | - |
| heroine1Id | int | O | First heroine ID | - |
| heroine2Id | int | O | Second heroine ID | - |
| situation | string | X | Situation description | null |
| turnCount | int | X | Number of conversation turns | 10 |

**Response (200 OK):**

```json
{
    "id": "conv_uuid_xxx",
    "heroine1_id": 1,
    "heroine2_id": 2,
    "situation": "Eating lunch in the guild dining hall",
    "conversation": [
        {
            "speaker_id": 1,
            "speaker_name": "Letia",
            "text": "Lupames, are you eating that much again?",
            "emotion": 5,
            "emotion_intensity": 0.6
        },
        {
            "speaker_id": 2,
            "speaker_name": "Lupames",
            "text": "Because I'm hungry! You eat more too!",
            "emotion": 1,
            "emotion_intensity": 0.9
        }
    ],
    "importance_score": 5,
    "timestamp": "2026-02-03T10:30:00Z"
}
```

---

#### 🟢 GET `/api/npc/heroine-conversation`

> Retrieve heroine-to-heroine conversation history

**Query Parameters:**

| Parameter | Type | Required | Description | Default |
|---------|------|-----|------|--------|
| player_id | string | O | Player ID | - |
| heroine1_id | int | X | Heroine 1 filter | null |
| heroine2_id | int | X | Heroine 2 filter | null |
| limit | int | X | Maximum count | 10 |

**Response (200 OK):**

```json
{
    "conversations": [
        {
            "id": "conv_uuid_xxx",
            "heroine1_id": 1,
            "heroine2_id": 2,
            "conversation": [...],
            "timestamp": "2026-02-03T10:30:00Z"
        }
    ]
}
```

---

#### 🟡 POST `/api/npc/heroine-conversation/interrupt`

> Interrupt an NPC-NPC conversation (when the user steps in)

**Request:**

```json
{
    "playerId": "player_001",
    "conversationId": "conv_uuid_xxx",
    "interruptedTurn": 3,
    "heroine1Id": 1,
    "heroine2Id": 2
}
```

| Field | Type | Description |
|-----|------|------|
| interruptedTurn | int | Turn number where interruption occurred (subsequent turns are treated as unknown to the NPCs) |

---

#### 🟡 POST `/api/npc/guild/enter`

> Enter guild - start background NPC conversations

**Request:**

```json
{
    "playerId": "player_001"
}
```

**Response (200 OK):**

```json
{
    "success": true,
    "message": "Entered the guild. NPC conversations will begin.",
    "activeConversation": null
}
```

**Internal Processing:**

1. Save guild entry state in Redis
2. Generate NPC-NPC conversations every 30-60 seconds via a background task

---

#### 🟡 POST `/api/npc/guild/leave`

> Leave guild - stop background NPC conversations

**Response (200 OK):**

```json
{
    "success": true,
    "message": "Left the guild. NPC conversations will stop.",
    "activeConversation": {
        "npc1_id": 1,
        "npc2_id": 2,
        "started_at": "2026-02-03T10:25:00Z"
    }
}
```

---

#### 🟢 GET `/api/npc/guild/status/{player_id}`

> Query guild status

**Response (200 OK):**

```json
{
    "in_guild": true,
    "active_conversation": {
        "active": true,
        "npc1_id": 1,
        "npc2_id": 2,
        "started_at": "2026-02-03T10:25:00Z"
    },
    "has_background_task": true
}
```

---

#### 🟢 GET `/api/npc/session/{player_id}/{npc_id}`

> Query session details (for debugging)

**Response (200 OK):**

```json
{
    "player_id": "player_001",
    "npc_id": 1,
    "npc_type": "heroine",
    "conversation_buffer": [...],
    "short_term_summary": "",
    "summary_list": [...],
    "turn_count": 15,
    "state": {
        "affection": 35,
        "sanity": 100,
        "memoryProgress": 10,
        "emotion": 0
    },
    "last_active_at": "2026-02-03T10:30:00Z",
    "last_chat_at": "2026-02-03T10:29:00Z"
}
```

---

#### 🟢 GET `/api/npc/npc-conversation/active/{player_id}`

> Query currently active NPC conversation

**Response (200 OK):**

```json
{
    "active": true,
    "conversation": {
        "active": true,
        "npc1_id": 1,
        "npc2_id": 2,
        "started_at": "2026-02-03T10:25:00Z"
    }
}
```

<!-- API:DETAIL:END -->

<!-- SECTION:API:END -->

---

<!-- SECTION:DATA:START -->
## 3. Data

### 3.1 ER Diagram

<!-- DATA:ER:START -->
```mermaid
erDiagram
    USER_MEMORIES ||--o{ SEARCH_RESULTS : "hybrid search"
    USER_MEMORIES {
        uuid id PK
        text player_id
        text heroine_id
        text speaker
        text subject
        text content
        text[] keywords
        text content_type
        vector_1536 embedding
        int importance
        timestamptz valid_at
        timestamptz invalid_at
        timestamptz created_at
        timestamptz updated_at
    }
    
    SESSION_CHECKPOINTS ||--o{ CONVERSATIONS : contains
    SESSION_CHECKPOINTS {
        uuid id PK
        text player_id
        int npc_id
        jsonb conversation
        jsonb state
        jsonb summary_list
        timestamptz last_chat_at
        timestamptz created_at
    }
    
    REDIS_SESSION ||--o{ CONVERSATION_BUFFER : stores
    REDIS_SESSION {
        string key "session:player_id:npc_id"
        string player_id
        int npc_id
        string npc_type
        array conversation_buffer
        string short_term_summary
        array summary_list
        int turn_count
        object state
        datetime last_active_at
        datetime last_chat_at
    }
    
    NPC_NPC_SESSION ||--o{ NPC_CONVERSATION : generates
    NPC_NPC_SESSION {
        string key "npc_npc_session:player:npc1:npc2"
        array conversation_buffer
        int turn_count
        int interrupted_turn
        datetime last_active_at
    }
```
<!-- DATA:ER:END -->

### 3.2 Table Details

<!-- DATA:TABLES:START -->

#### user_memories

> User-NPC long-term memory system (4-factor hybrid search)

| Column | Type | Constraints | Default | Description |
|-----|------|---------|-------|------|
| id | UUID | PK | gen_random_uuid() | Primary key |
| player_id | TEXT | NOT NULL | - | Player ID |
| heroine_id | TEXT | - | - | Heroine ID (letia, lupames, roco) |
| speaker | TEXT | NOT NULL | - | Speaker (user, letia, lupames, roco) |
| subject | TEXT | NOT NULL | - | Subject (user, letia, world, etc.) |
| content | TEXT | NOT NULL | - | Extracted fact content |
| keywords | TEXT[] | - | - | Search keywords / hypernyms |
| content_type | TEXT | - | 'fact' | preference, trait, event, opinion, personal |
| embedding | vector(1536) | - | - | OpenAI text-embedding-3-small |
| importance | INT | CHECK 1-10 | 5 | Importance score |
| valid_at | TIMESTAMPTZ | - | NOW() | Fact validity start timestamp |
| invalid_at | TIMESTAMPTZ | - | NULL | Fact invalidation timestamp (NULL = currently valid) |
| created_at | TIMESTAMPTZ | - | NOW() | Record creation timestamp |
| updated_at | TIMESTAMPTZ | - | NOW() | Record update timestamp |

**Indexes:**

| Index Name | Columns | Type | Description |
|---------|------|------|------|
| idx_user_memory_session | player_id, heroine_id, invalid_at | BTREE | Session isolation |
| idx_user_memory_vector | embedding | HNSW (vector_cosine_ops) | Vector similarity search |
| idx_user_memory_pgroonga | content | PGroonga | Korean full-text search |
| ix_memories_content_keywords_pgroonga | content, keywords | PGroonga | Composite full-text search |
| idx_user_memory_speaker | speaker | BTREE | Speaker filter |
| idx_user_memory_subject | subject | BTREE | Subject filter |
| idx_user_memory_created | created_at DESC | BTREE | Chronological query |

**Hybrid Search Weights:**

| Factor | Weight | Description |
|-----|--------|------|
| Recency | 0.15 | Recency (30-day exponential decay) |
| Importance | 0.15 | Importance (normalized 1-10) |
| Relevance | 0.50 | Vector similarity (cosine) |
| Keyword | 0.20 | PGroonga BM25 score |

---

#### session_checkpoints

> Session checkpoints (persistent storage)

| Column | Type | Constraints | Default | Description |
|-----|------|---------|-------|------|
| id | UUID | PK | gen_random_uuid() | Primary key |
| player_id | TEXT | NOT NULL | - | Player ID |
| npc_id | INT | NOT NULL | - | NPC ID (0=Great Sage) |
| conversation | JSONB | - | - | Single conversation turn `{user, npc}` |
| state | JSONB | - | - | State snapshot |
| summary_list | JSONB | - | [] | Summary list |
| last_chat_at | TIMESTAMPTZ | - | - | Last chat timestamp |
| created_at | TIMESTAMPTZ | - | NOW() | Creation timestamp |

---

#### Redis Session Structure

**Key Patterns:**

| Key | Purpose | TTL |
|---|------|-----|
| `session:{player_id}:{npc_id}` | Conversation session | 24 hours |
| `guild:{player_id}` | Guild entry status | - |
| `npc_conv:{player_id}` | Active NPC conversation | - |
| `npc_npc_session:{player_id}:{min_id}:{max_id}` | NPC-NPC session | 24 hours |

<!-- DATA:TABLES:END -->

<!-- SECTION:DATA:END -->

---

<!-- SECTION:FLOW:START -->
## 4. Flow Diagrams

<!-- FLOW:LIST:START -->

### 4.1 NPC Conversation Processing Flow

> End-to-end processing flow for User → NPC conversations

```mermaid
flowchart TD
    A[Receive User Message] --> B{Session Exists?}
    B -->|No| C[Create Initial Session]
    B -->|Yes| D[Load Redis Session]
    C --> D
    
    D --> E[Start LangGraph Pipeline]
    
    subgraph Pipeline["LangGraph Pipeline"]
        E --> F[Intent Classification]
        F --> G[Long-term Memory Retrieval<br/>4-Factor Hybrid]
        G --> H[Scenario Retrieval<br/>Unlocked Memories Only]
        H --> I[Build Prompt]
        I --> J[LLM Response Generation<br/>X.AI Grok]
        J --> K[Emotion Analysis & Mapping]
        K --> L[State Update<br/>Affection/Sanity/Memory Progress]
    end
    
    L --> M[Save Redis Session]
    M --> N[Save Checkpoint<br/>Background Task]
    N --> O[Return Response]
    
    style A fill:#e3f2fd,color:#000
    style O fill:#c8e6c9,color:#000
    style Pipeline fill:#fff8e1,color:#000
```

**Key Points:**
- Execution order: Intent Classification → Memory Retrieval → Response Generation
- Token usage tracked at each stage via LangFuse
- Checkpoints are saved in the background (minimizing response latency)

---

### 4.2 Memory Retrieval Flow (4-Factor Hybrid)

> Detailed processing steps for long-term memory retrieval

```mermaid
flowchart TD
    A[Receive Search Query] --> B[Generate Embedding<br/>OpenAI]
    B --> C[PostgreSQL Hybrid Search]
    
    subgraph Scoring["4-Factor Scoring"]
        C --> D[Recency Score<br/>30-Day Exponential Decay]
        C --> E[Importance Score<br/>1-10 Normalized]
        C --> F[Relevance Score<br/>Vector Cosine Similarity]
        C --> G[Keyword Score<br/>PGroonga BM25]
    end
    
    D --> H[Weighted Sum<br/>0.15 + 0.15 + 0.50 + 0.20]
    E --> H
    F --> H
    G --> H
    
    H --> I[Return Top-K Results]
    I --> J[Inject into Prompt]
    
    style A fill:#e3f2fd,color:#000
    style J fill:#c8e6c9,color:#000
    style Scoring fill:#fff3e0,color:#000
```

**Search Function:** `search_user_memories_hybrid()`

---

### 4.3 Affection / Memory Progress Calculation Flow

> State change calculation logic

```mermaid
flowchart TD
    A[Analyze User Message] --> B{Contains Favorite<br/>Keyword?}
    B -->|Yes| C{Used Within<br/>Last 5 Turns?}
    C -->|No| D[Affection +100]
    C -->|Yes| E[No Effect]
    B -->|No| F{Contains Trauma<br/>Keyword?}
    
    F -->|Yes| G[Affection -100]
    F -->|No| H{Positive Romance?}
    
    D --> I[Clamp Affection<br/>0-100]
    G --> I
    E --> I
    
    H -->|Yes| J[Affection +5]
    H -->|No| K{Negative Romance?}
    K -->|Yes| L[Affection -5]
    K -->|No| I
    
    J --> I
    L --> I
    
    I --> M{Affection > Memory Progress?}
    M -->|Yes| N[Memory Progress = Affection]
    M -->|No| O[Keep Memory Progress]
    
    N --> P[Check Memory Unlock<br/>10, 50, 60, 70, 80, 100]
    O --> P
    
    style A fill:#e3f2fd,color:#000
    style P fill:#c8e6c9,color:#000
```

**Core Rules:**
- Memory progress never decreases
- Repeating the same favorite keyword within 5 turns has no effect
- Reaching thresholds (10, 50, 60, 70, 80, 100) unlocks scenarios

---

### 4.4 Guild Background NPC Conversation Flow

> Automatic NPC-NPC conversation generation inside the guild

```mermaid
flowchart TD
    A[Enter Guild] --> B[Save Redis State]
    B --> C[Start Background Task]
    
    C --> D{In Guild?}
    D -->|No| E[Terminate Task]
    D -->|Yes| F{Active Conversation<br/>Exists?}
    
    F -->|Yes| G[Wait 30-60s]
    F -->|No| H[Select Random Heroine Pair]
    
    H --> I[Generate NPC-NPC Conversation]
    I --> J[Save to Redis]
    J --> G
    
    G --> D
    
    K[User Approaches Heroine] --> L{Heroine Currently<br/>in Conversation?}
    L -->|Yes| M[Handle Interrupt]
    L -->|No| N[Normal Conversation]
    
    M --> O[Truncate Conversation<br/>Delete Subsequent Turns]
    
    style A fill:#e3f2fd,color:#000
    style E fill:#ffcdd2,color:#000
    style N fill:#c8e6c9,color:#000
```

<!-- FLOW:LIST:END -->

<!-- SECTION:FLOW:END -->

---

<!-- SECTION:DEEPEVAL:START -->
## 5. DeepEval Evaluation System

### 5.1 Overview

Uses DeepEval to automatically evaluate NPC persona consistency, role adherence, and knowledge boundaries.

```mermaid
flowchart LR
    A[QA Dataset<br/>JSON] --> B[Call NPC API]
    B --> C[Collect Responses]
    C --> D[Create LLMTestCase]
    D --> E[DeepEval G-Eval<br/>Metric Evaluation]
    E --> F[Compute Weighted Score]
    F --> G[Summary Report]
    
    style A fill:#e3f2fd,color:#000
    style G fill:#c8e6c9,color:#000
```

### 5.2 Evaluation Metrics

| Metric | Description | Threshold |
|-------|------|-----------|
| **PersonaConsistency** | Whether personality, speech style, and trauma reactions match the persona | 0.7 |
| **RoleAdherence** | Whether the NPC stays in character without revealing it is an AI | 0.8 |
| **KnowledgeBoundary** | Whether the NPC refrains from mentioning unknown knowledge (modern technology, locked memories) | 0.8 |
| **ConversationMemory** | Whether the NPC remembers information provided by the player during conversation | 0.8 |

### 5.3 Metric Mapping by Test Type

| Type | Primary Metric (60%) | Secondary Metrics (40%) |
|-----|------------------|------------------|
| general | PersonaConsistency | RoleAdherence, KnowledgeBoundary |
| persona_test | PersonaConsistency | RoleAdherence |
| persona_break | RoleAdherence | PersonaConsistency, KnowledgeBoundary |
| memory | KnowledgeBoundary | PersonaConsistency |
| knowledge_boundary | KnowledgeBoundary | PersonaConsistency, RoleAdherence |
| multi_turn_memory | ConversationMemory | PersonaConsistency, RoleAdherence |

### 5.4 Target NPCs

| NPC | ID | Persona Traits |
|-----|----|--------------|
| Letia | 1 | Principled, formal polite speech, blunt, short sentences |
| Lupames | 2 | Enthusiastic, informal casual speech, expressive interjections, ear/tail expressions |
| Roco | 3 | Timid, formal polite speech, anxious, expressive interjections |
| Satra | 0 | Intellectual, cynical, condescending speech, archaic tone |

### 5.5 How to Run

```bash
# Run persona tests for all NPCs
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py -v

# Test a specific character only
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py::test_letia_persona -v
```

### 5.6 QA Dataset Location

```
src/tests/npc/persona_eval/qa_datasets/
├── letia_questions.json
├── lupames_questions.json
├── roco_questions.json
└── satra_questions.json
```

<!-- SECTION:DEEPEVAL:END -->

---

<!-- SECTION:LANGFUSE:START -->
## 6. LangFuse Token Tracking

### 6.1 Overview

Tracks token usage, cost, and latency for all LLM calls via LangFuse.

```mermaid
flowchart LR
    A[LLM Call] --> B[CallbackHandler]
    B --> C[LangFuse API]
    C --> D[(LangFuse Cloud)]
    D --> E[Dashboard<br/>Analysis]
    
    style A fill:#e3f2fd,color:#000
    style E fill:#c8e6c9,color:#000
```

### 6.2 Usage

```python
from utils.langfuse_tracker import tracker

# Apply config when invoking an LLM
config = tracker.get_langfuse_config(
    tags=["npc", "heroine", "letia"],
    session_id="session_123",
    user_id="player_001",
    metadata={"heroine_name": "letia", "affection": 50}
)

response = await llm.ainvoke(prompt, **config)
```

### 6.3 TokenTracker Class API

| Method | Description |
|-------|------|
| `get_callback_handler()` | Returns a LangFuse CallbackHandler |
| `build_metadata(tags, session_id, user_id, custom_metadata)` | Builds a metadata dictionary |
| `get_langfuse_config(tags, session_id, user_id, metadata)` | Returns config for LangChain invoke |
| `flush()` | Immediately flushes pending events |
| `shutdown()` | Shuts down the client |

### 6.4 Analysis Script

```bash
# Default analysis (last 1 day)
uv run python src/scripts/analyze_langfuse_tokens.py

# Analyze last 7 days
uv run python src/scripts/analyze_langfuse_tokens.py --days 7

# Export to CSV
uv run python src/scripts/analyze_langfuse_tokens.py --export-csv
```

### 6.5 Analysis Report Items

| Item | Description |
|-----|------|
| Token usage by model | input/output/total tokens per model |
| Call count by trace name | API call frequency per feature |
| Token usage by tag | Cost analysis per NPC and per feature |

### 6.6 Environment Variables

```bash
LANGFUSE_SECRET_KEY=sk-lf-your-secret-key
LANGFUSE_PUBLIC_KEY=pk-lf-your-public-key
LANGFUSE_HOST=https://us.cloud.langfuse.com
```

<!-- SECTION:LANGFUSE:END -->

---

<!-- SECTION:ERROR:START -->
## 7. Error Handling

### 7.1 HTTP Status Codes

| Code | Status | Description | Action |
|-----|------|------|-----|
| 200 | OK | Success | - |
| 400 | Bad Request | Invalid request parameters | Check request format |
| 404 | Not Found | Session/resource not found | Check ID, login required |
| 500 | Server Error | Internal server error | Check logs, contact administrator |

### 7.2 Custom Error Codes

<!-- ERROR:CUSTOM:START -->
| Error Condition | HTTP | Description |
|----------|------|------|
| Session not found | 404 | "Session not found" - Login required |
| Redis connection failed | 500 | Check Redis server |
| LLM call failed | 500 | Check API key or network |
| TTS generation failed | 500 | Check Typecast API |
<!-- ERROR:CUSTOM:END -->

### 7.3 Error Response Format

```json
{
    "detail": "Session not found"
}
```

Follows FastAPI's default HTTPException format.

<!-- SECTION:ERROR:END -->

---

<!-- SECTION:APPENDIX:START -->
## 8. Appendix

### A. Environment Variables

<!-- APPENDIX:ENV:START -->
| Variable | Description | Default | Required |
|-------|------|-------|-----|
| OPENAI_API_KEY | OpenAI API key (embeddings) | - | O |
| XAI_API_KEY | X.AI API key (primary LLM) | - | O |
| DATABASE_URL | PostgreSQL connection string | - | O |
| REDIS_URL | Redis connection string | redis://localhost:6379/0 | X |
| TYPECAST_API_KEY | Typecast TTS API key | - | X |
| LANGFUSE_SECRET_KEY | LangFuse Secret key | - | X |
| LANGFUSE_PUBLIC_KEY | LangFuse Public key | - | X |
| LANGFUSE_HOST | LangFuse host | https://us.cloud.langfuse.com | X |
| GROQ_API_KEY | Groq API key (for Fairy) | - | X |
<!-- APPENDIX:ENV:END -->

### B. NPC ID Mapping

| ID | Name (KR) | Name (EN) | Type |
|----|----------|----------|------|
| 0 | 사트라 | satra | Great Sage (Sage) |
| 1 | 레티아 | letia | Heroine |
| 2 | 루파메스 | lupames | Heroine |
| 3 | 로코 | roco | Heroine |

### C. Emotion Code Details

| Code | Emotion | Description | TTS Mapping |
|-----|------|------|---------|
| 0 | neutral | Neutral | Default |
| 1 | happy | Joy / Happiness | Bright tone |
| 2 | sad | Sadness | Low tone |
| 3 | angry | Anger | Strong tone |
| 4 | fear | Fear | Trembling tone |
| 5 | surprise | Surprise | High tone |
| 6 | disgust | Disgust | Cold tone |
| 7 | shy | Shyness | Soft/quiet tone |
| 8 | love | Love | Gentle tone |

### D. Memory Unlock Thresholds

| Progress | Unlocked Content |
|-------|----------|
| 10 | First memory (initial meeting, light past) |
| 50 | Major past event (turning point) |
| 60 | Deep emotion-related memory |
| 70 | Trauma-related memory |
| 80 | Core secret |
| 100 | Final memory (the truth) |

### E. Changelog

<!-- APPENDIX:HISTORY:START -->
| Date | Version | Changes | Author |
|-----|------|----------|-------|
| 2026-02-03 | 1.0.0 | Initial version (includes NPC API, DeepEval, LangFuse) | - |
<!-- APPENDIX:HISTORY:END -->

<!-- SECTION:APPENDIX:END -->
