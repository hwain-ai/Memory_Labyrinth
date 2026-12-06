# Comprehensive Summary of NPC Conversation Features

> **Language:** [한국어](../NPC_CONTEXT.md) | English

## 1. System Architecture Overview

- **Core Framework:** LangGraph (State management, Workflow)

- **API Interface:** FastAPI (Streaming & Sync Support)

- **Database:**

    - **Short-term:** Redis (Recent 20-turn conversation buffer, state values, 24-hour TTL)

    - **Long-term:** Supabase PostgreSQL (pgvector + PGroonga)

- **LLM:**
    - Intent Classification: "grok-4-fast-non-reasoning"
    - Response Generation: "grok-4-fast-non-reasoning"
    - Duplicate Detection: "GPT5-mini"

- **TTS:** Typecast API (WAV -> Base64 encoding)


# 2. Memory System

To overcome the limitations of simple vector search, we adopted **hybrid search** and a **structured storage approach**.

## **Long-term Memory** — Replacing Mem0 and Building In-House

Initially, we considered the `Mem0` library because, according to the locomo benchmark results, it achieved 26% higher response accuracy compared to OpenAI's memory and outperformed langmem(langchain), MemGPT, and A-Mem; however, we transitioned to a **PostgreSQL-based in-house hybrid system** for the following reasons.

### Lack of Metadata (Contextual Ambiguity):
- Because Mem0 simply stores plain text, it is difficult to clearly distinguish between `Speaker` and `Subject`. Since it was unclear "who said what about whom," there was a risk of hallucination, such as an NPC mistaking the user's information for its own.

### Limitations of Search Logic (Search Flexibility):
- Mem0 is centered on vector similarity (Relevance).
- However, in a conversation system, **Recency**, **Importance**, and **Keyword** matching must also be considered in combination to enable natural recall.

### Speed
- When using the same "grok-4-fast-non-reasoning" model, latency in the in-house hybrid system was reduced from the low 3-second range to the 2–3 second range.

# A. Storage Method (Fact Extraction)

- Long-term memories are retrieved via RAG and stored per `playerId`.

## USER-NPC Conversation
- **Table:** `user_memories`
    - Memory retrieval table
- **Structure:**
player_id, heroine_id, Speaker, Subject, Content, **keywords(TEXT[])**, Content_type (preference/event/evaluation, etc.), importance, created_at (creation time), valid_at (activation time), invalid_at (deactivation time), updated_at (update time: upon embedding regeneration or importance re-evaluation)
- **Features:**
    - LLM extracts content+keywords (JSON): includes subject/object/relation/topic + **hypernym (parent) categories**
    - Embedding input: concatenated as `"content (Keywords: ...)"` before generation to expand semantic coverage
    - Stores the keywords array as-is and searches via the PGroonga index `(content, keywords)`
    - **Preference change detection:** When a new preference arrives, invalidates existing data (`invalid_at`) to maintain freshness
    - **Duplicate prevention:** LLM evaluates when embedding similarity is 0.55 or higher; unconditionally treated as duplicate when 0.9 or higher

## NPC-NPC Conversation
- **Table:** `npc_npc_checkpoints`
    - Stores full logs of NPC-to-NPC conversations (for interruption handling)
    - Stores the entire conversation in JSON format in the `conversation` column
- **Table:** `npc_npc_memories`
    - Long-term memories between NPCs (stored after Fact extraction)
    - Includes `speaker_id` and `subject_id` to support 4-factor hybrid search

- **Table:** `session_checkpoint`
    - Stores raw conversation logs saved at checkpoints
    - Stores `state` information
    - Stores summary list (`summary_list`)

# B. Retrieval Algorithm (Hybrid Retrieval)

Memories are retrieved by computing a weighted sum of 4 factors.

$$Score = (w_{recency} \times Recency) + (w_{importance} \times Importance) + (w_{relevance} \times Relevance) + (w_{keyword} \times Keyword)$$

- **Recency:** Applies exponential decay function (`exp(-days/30)`), weight 0.15.
- **Importance:** Normalized on a 1–10 scale (`importance/10`), weight 0.15.
- **Relevance:** `pgvector` (Cosine Similarity), weight 0.50.
- **Keyword:** `PGroonga` (content+keywords BM25, optimized for Korean morphological search), weight 0.20.

**Default Weights:**
- Recency: 0.15
- Importance: 0.15
- Relevance: 0.50
- Keyword: 0.20

- Search targets
    - `user_memories`: USER-NPC conversation memories
    - `npc_npc_memories`: NPC-NPC conversation memories

# C. Time-Based Queries

When a user utterance contains time-related keywords (e.g., "yesterday" / `어제`, "recently" / `최근`, "all" / `전부`), a specific SQL function is called instead of vector search to improve accuracy.

1. "yesterday" (`어제`) -> `get_memories_days_ago(1)`
2. "the day before yesterday" (`그제/그저께`) -> `get_memories_days_ago(2)`
3. "N days ago" (`N일 전`) -> `get_memories_days_ago(N)`
4. "recently / lately / past few days" (`최근/요즘/며칠`) -> `get_recent_memories(7)`
5. "all / everything / everything you remember" (`전부/다/모든/기억하는 거`) -> `get_valid_memories`
6. "Month N, Day N" (`N월 N일`) -> `get_memories_at_point`
7. "X-day of the week before last" (`지지난주 X요일`) -> `get_memories_at_point`
8. "X-day of last week" (`지난주 X요일`) -> `get_memories_at_point`
9. Default -> `search_memory_sync` (Hybrid search)

# D. Affection and Memory Progress

## Memory Unlocking Based on Changes in Affection
- `memoryProgress` increases when `affection` increases only when `affection` is equal to or higher than `memoryProgress`.
- When `memoryProgress` crosses a threshold (10, 50, 60, 70, 80, 100), the corresponding memory DB becomes accessible (retrieved via RAG and inserted into the prompt).
- Once a `memoryProgress` threshold is crossed, utterances that would normally not be classified as scenario DB queries (e.g., "Why did you go to that forest back then?") are classified as scenario inquiries using the recent 3 conversation turns (1 turn = 1 USER-NPC dialogue pair) and recently unlocked memory information (valid for the next 5 turns) injected during intent classification, enabling the NPC to answer follow-up questions.


## Attitude Changes Based on Affection
- Attitude changes across tiers: 0–29 / 30–59 / 60–89
- Enters depressed mode when `sanity` is 0

# E. Short-Term Memory
- Included in the prompt
- Recent 5 turns of dialogue injected into the prompt
- Summarized conversation injected into the prompt

## Short-Term Memory Summarization Method
### Problems with Conventional Summarization
- Summarizing all content causes loss of detail; eventually, unintelligible stale junk data accumulates and wastes the context window.
- Therefore it must be cleared, but clearing everything all at once leaves the conversation with no summary at the moment it is wiped.

### Solution
- Generate the first summary when the conversation reaches 10 or more turns (1 turn = 1 USER-NPC dialogue pair).
- Afterward, generate a summary when 20 or more turns have passed OR 1 hour or more has elapsed: considering only 20 turns could result in no summary being generated even after dozens of days, whereas considering only 1 hour could allow too many conversations to accumulate before a summary is generated.
- Summaries are managed as a chronological list and deleted if the count exceeds 5 OR if 3 or more hours have elapsed and importance is 2 or lower.
- However, because importance is stored alongside each summary, if the item has the highest importance, its importance is decremented by 1 and the next oldest item is deleted instead.

---

# 3. Conversation Pipeline

The process by which an NPC responds when a user sends a message.

### Step 1: Input Analysis and State Update

- **Keyword Analysis:** Detects 'favorite words (+)' and 'trauma words (-)' via Python code and immediately updates `Affection` and `Sanity`.

- **Memory Unlock Detection:** Activates `newly_unlocked_scenario` when `MemoryProgress` exceeds specific thresholds (10, 50, 60, 70, 80, 100, etc.).


### Step 2: Intent Classification

- Classifies the intent of the user's utterance via an LLM. Heroines and the Grand Sage use different intent classifications.
- **Optimization:** Optimized for speed with `max_tokens=20`.

**Heroine Intent Classification (4 types):**
1. **General:** Everyday conversation (minimizes search).

2. **Memory_recall:** Recalling past conversations ("What did we eat earlier?", "What do you think of Lupames?").

3. **Scenario_inquiry:** Questions about lore/past/secrets ("Where is your hometown?", "Why did you go to the forest back then?", "The memory that recently returned").

    - Follow-up question handling: If demonstrative expressions referring to a recently unlocked memory (e.g., "back then", "that", "what you just mentioned") are present, immediately maps to the corresponding scenario.

4. **Heroine_recall:** Questions about conversations with other NPCs ("What did you talk about with Lupames?", "What conversation did you have with Letia?").

**Grand Sage Intent Classification (3 types):**
1. **General:** Everyday conversation, greetings, jokes, and questions about Satra personally.
2. **Memory_recall:** Questions about past conversations/experiences shared between the player and the Grand Sage ("What did we talk about earlier?", "What did we do yesterday?").
3. **Worldview_inquiry:** Questions about the worldview, nations, races, dungeons, Dimensium, and the player's (Mentor's) past/abilities, etc.


### Step 3: Context Construction

- **Persona:** Dynamic persona injection based on current Affection/Sanity state.

- **Scenarios:** PGroonga + Vector hybrid search on the `heroine_scenarios` table.

- **Retrieved Memories:** Long-term memories retrieved according to intent classification.

- **Recent Dialogue:** Recent dialogue fetched from Redis (Short-term).


### Step 4: Response Generation (LLM Generation)

- Outputs text reflecting the persona's speech style within the configured `max_token` limit.

- Derives emotional state (`emotion`) and emotion intensity (`emotion_intensity`) as integer values from 0 to 6 (neutral, joy, sorrow, etc.).
- **Token Optimization (Token Capping):** Sets `max_tokens=200` to guarantee response speed.


### Step 5: TTS Generation (Optional)

- Calls the Typecast API to convert text into audio (WAV), encodes it in Base64, and includes it in the response.
- Reason for using Base64 encoding: Embeds binary data as a string within a JSON response, enabling text + state + audio to be sent in a single request.
- Includes emotion and emotion intensity.
- Maps the `emotion` value to TTS emotion presets (`joy->happy`, `sorrow->sad`, etc.).
- Emotion intensity (`emotion_intensity`): 0–2
- Voice mapping per NPC: Letia(1)=Mio, Lupames(2)=Sora, Roco(3)=Saeron, Satra(0)=Yubin


---

# 4. NPC-NPC Conversation System

A feature where NPCs converse with one another without player intervention, expanding the worldview.
- Separate conversation threads exist for each pair: `NPC_A`–`NPC_B` / `NPC_B`–`NPC_C` / `NPC_A`–`NPC_C`
- **Model Optimization:** Reduced generation time (50s -> ~6s range) using lightweight models and strict prompt strategies.
- **Generation Method:** Calling `POST /api/npc/heroine-conversation/generate` generates a multi-turn conversation (e.g., 10 turns) in one call and stores it in the DB.

- **Independent Memory:** Uses the `npc_npc_memories` and `npc_npc_checkpoints` tables.

- **Dynamic Prompting:**

    - Queries the current state (`MemoryProgress`) of both NPCs and injects separate `[Exclusive Information]` sections into the prompt so each NPC converses within their respective unlocked memory scope.

- **User Intervention (Interruption):**

    - When the user speaks during an NPC-to-NPC conversation, `interruptedTurn` is recorded.

    - Interruption handling process:
        1. Truncate checkpoint: Delete turns after `interruptedTurn` from the `npc_npc_checkpoints` table
        2. Invalidate long-term memories: Set `invalid_at` on memories after `interruptedTurn` in the `npc_npc_memories` table
        3. Truncate Redis session: Delete conversation buffer turns after `interruptedTurn` from `npc_npc_session`

    - Afterward, conversation content after that turn is treated as "never happened" (Invalidated).

    - When the user asks "What were you just talking about with them?" (`Heroine_recall`), the NPC summarizes and answers using only the content up to the interruption point.

## Attitude Changes Based on Sanity
- Enters depressed mode when sanity is 0

# 5. Key Implementation Highlights and Optimizations

- **Asynchronous / Background Storage:** To improve response latency, DB writes other than Redis (User Memory, Checkpoint) are processed as background tasks after returning the response.

- **Supabase Optimization:** Configures `prepare_threshold=0` to prevent query conflicts in the Transaction Mode Pooler.

- **No ORM:** Uses Raw SQL (`SQLAlchemy text()`) for precise control over `pgvector` and complex hybrid scoring queries.

- **Scenario Seeding:** Leverages the `metadata` column to improve keyword/synonym-based retrieval recall.

- **Session Management:** Stores the recent 20-turn conversation buffer in Redis (24-hour TTL), and restores it from the `session_checkpoint` table upon login.

This architecture is designed to implement **"NPCs that remember"**, **"evolving relationships"**, and **"organic interactions"**.
