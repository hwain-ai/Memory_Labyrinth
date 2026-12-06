# NPC System Data Flow Document

> **Language:** [한국어](../NPC_DATA_FLOW.md) | English

## 1. Game Login (`POST /api/npc/login`)

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "playerId": "10001",                                                  │
│   "scenarioLevel": 3,                                                   │
│   "heroines": [                                                         │
│     {"heroineId": 1, "affection": 50,                                   │
│      "memoryProgress": 30, "sanity": 100}                               │
│   ]                                                                     │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           Processing Steps                              │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. Create session data for each heroine                                 │
│    - player_id, npc_id, npc_type                                        │
│    - conversation_buffer: restored from Supabase checkpoint             │
│    - state: {affection, sanity, memoryProgress, emotion,                │
│              player_known_name}                                         │
│    - player_known_name: restored from checkpoint                        │
│      (persists even after server restart)                               │
│                                                                         │
│ 2. Save session to Redis (TTL: 24 hours)                                │
│    - Key: "session:{playerId}:{heroineId}"                              │
│    - Example: "session:10001:1"                                         │
│                                                                         │
│ 3. Also create Grand Sage session                                       │
│    - Key: "session:{playerId}:0"                                        │
│    - player_known_name is also restored from checkpoint                 │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "success": true,                                                      │
│   "message": "Session initialized successfully"                         │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Heroine Chat (`POST /api/npc/heroine/chat/sync`)

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "playerId": "10001",                                                  │
│   "heroineId": 1,                                                       │
│   "text": "How are you feeling today?"                                  │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Step 1: Load Session                            │
├─────────────────────────────────────────────────────────────────────────┤
│ Look up session in Redis                                                │
│ Key: "session:10001:1"                                                  │
│                                                                         │
│ Lookup result:                                                          │
│ {                                                                       │
│   "player_id": 10001,                                                   │
│   "npc_id": 1,                                                          │
│   "conversation_buffer": [...previous dialogue...],                     │
│   "state": {                                                            │
│     "affection": 50, "sanity": 100, "memoryProgress": 30,               │
│     "player_known_name": "Minsu"  <- Player name remembered by the NPC  │
│   }                                                                     │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   Step 2: Intent Classification (Router)                │
├─────────────────────────────────────────────────────────────────────────┤
│ Call LLM to classify user message intent (max_tokens=20 for latency)    │
│                                                                         │
│ Heroine intent categories (4 types):                                    │
│ 1. "general": Casual conversation -> minimize search, generate directly │
│ 2. "memory_recall": Past conversation recall -> User Memory 4-factor    │
│    hybrid search                                                        │
│    e.g., "What did we eat before?", "What do you think of Lupames?"     │
│ 3. "scenario_inquiry": Lore/past/secret questions -> DB scenario search │
│    e.g., "Where is your hometown?", "Why did you go to the forest?",    │
│          "What memory recently came back?"                              │
│ 4. "heroine_recall": Questions about conversations with other NPCs ->   │
│    NPC-NPC memory search                                                │
│    e.g., "What did you talk about with Lupames?",                       │
│          "What did you talk about with Letia?"                          │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
        ┌──────────────────┬─────────┴────────┬──────────────────┐
        ▼                  ▼                  ▼                  ▼
┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│    general     │ │ memory_recall  │ │  scenario_inq  │ │ heroine_recall │
│ (Direct Gen.)  │ │ (User Memory)  │ │ (Scenario DB)  │ │ (NPC-NPC Mem.) │
└───────┬────────┘ └───────┬────────┘ └───────┬────────┘ └───────┬────────┘
        │                  │                  │                  │
        │                  ▼                  ▼                  ▼
        │            ┌────────────────────────────────────────────────────┐
        │            │           Perform Intent-Specific Search           │
        │            ├────────────────────────────────────────────────────┤
        │            │ memory_recall:                                     │
        │            │   -> search_user_memories_hybrid()                 │
        │            │   -> 4-factor hybrid scoring                       │
        │            │   -> Search in user_memories                       │
        │            │                                                    │
        │            │ scenario_inquiry:                                  │
        │            │   -> Search heroine_scenarios table                │
        │            │   -> Filter by memoryProgress                      │
        │            │   -> Hybrid search (pgvector + PGroonga)           │
        │            │                                                    │
        │            │ heroine_recall:                                    │
        │            │   -> search_npc_npc_memories_hybrid()              │
        │            │   -> Search in npc_npc_memories                    │
        │            │   -> Return memories valid up to interruption      │
        │            └─────────────────────────┬──────────────────────────┘
        │                                      │
        └────────────────────────────┬─────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Step 3: Response Generation (Generate)               │
├─────────────────────────────────────────────────────────────────────────┤
│ Prompt Composition:                                                     │
│ ┌─────────────────────────────────────────────────────────────────────┐ │
│ │ You are the heroine Letia.                                          │ │
│ │                                                                     │ │
│ │ [Current State]                                                     │ │
│ │ - Affection: 50, Sanity: 100, Memory Progress: 30                   │ │
│ │                                                                     │ │
│ │ [Persona]                                                           │ │
│ │ Name: Letia                                                         │ │
│ │ Personality: Values principles and discipline; stiff like a soldier │ │
│ │ Speech Style: Formal / polite speech                                │ │
│ │ [Current Affection Level: mid]                                      │ │
│ │ Reaction Style: Guard slightly lowered, occasional interest,        │ │
│ │                 still blunt                                         │ │
│ │                                                                     │ │
│ │ [Worldview Context]                                                 │ │
│ │ - Mentor: Player Name: Minsu  <- Shown if player_known_name exists  │ │
│ │                                                                     │ │
│ │ [Long-Term Memory] Player said yesterday that they like food        │ │
│ │ [Unlocked Scenario] Letia basic memory info...                      │ │
│ │ [Recent Dialogue] ...                                               │ │
│ │ [Player Message] How are you feeling today?                         │ │
│ └─────────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│ LLM Response (JSON):                                                    │
│ {                                                                       │
│   "thought": "Asking my mood out of nowhere... what a strange person",  │
│   "text": "...What? Why are you asking something like that all of a     │
│           sudden?",                                                     │
│   "emotion": 0,                                                         │
│   "affection_delta": 2,                                                 │
│   "sanity_delta": 0                                                     │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Step 4: Post-Processing (Post Process)               │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. State Calculation:                                                   │
│    - new_affection = 50 + 2 = 52                                        │
│    - new_sanity = 100 + 0 = 100                                         │
│    - new_memoryProgress = calculate_memory_progress(52, 30, 2) = 32     │
│      (Since affection 50 >= memoryProgress 30, also increases by +2)    │
│                                                                         │
│ 2. Update Redis Session:                                                │
│    - state.affection = 52                                               │
│    - state.emotion = 0                                                  │
│    - Append turn to conversation_buffer                                 │
│                                                                         │
│ 3. Save Conversation to User Memory (LLM Fact Extraction - Background): │
│    - Includes speaker, subject, and content_type metadata               │
│    - Extract content + keywords (JSON): subject/object/relation +       │
│      broader parent categories                                          │
│    - Embedding input: combined as "content (Keywords: ...)"             │
│    - Store keywords array together; check duplicates/conflicts first    │
│    - Duplicate/conflict check: >= 0.9 auto-duplicate; >= 0.55 LLM check │
│    - Player name extraction: LLM directly extracts player_name field    │
│      (e.g., "I'm Minsu" -> player_name: "Minsu")                        │
│    - On name detection: save to Redis session + Supabase checkpoint     │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "text": "...What? Why are you asking something like that all of a     │
│           sudden?",                                                     │
│   "emotion": 0,                                                         │
│   "affection": 52,                                                      │
│   "sanity": 100,                                                        │
│   "memoryProgress": 32                                                  │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Grand Sage Chat (`POST /api/npc/sage/chat/sync`)

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "playerId": "10001",                                                  │
│   "text": "What kind of place is this world?"                           │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Step 1: Load Session                            │
├─────────────────────────────────────────────────────────────────────────┤
│ Redis Key: "session:10001:0" (npc_id=0 is the Grand Sage)               │
│                                                                         │
│ {                                                                       │
│   "state": {"scenarioLevel": 3, "emotion": "neutral"}                   │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     Step 2: Intent Classification                       │
├─────────────────────────────────────────────────────────────────────────┤
│ Classification categories:                                              │
│ - "general": Casual conversation                                        │
│ - "memory_recall": Questions about past conversations with the player   │
│ - "worldview_inquiry": Worldview/lore questions -> DB scenario search   │
│                                                                         │
│ In this case: "worldview_inquiry" (worldview question)                  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        Step 3: Scenario Search                          │
├─────────────────────────────────────────────────────────────────────────┤
│ Condition: scenario_level <= 3 (only search up to current level)        │
│                                                                         │
│ Search results:                                                         │
│ - Level 1: "Lethe is a medieval fantasy planet where memory and         │
│             oblivion intertwine..."                                     │
│ - Level 2: "The Narga Alliance is a nation formed by 6 races..."        │
│ - Level 3: "Kadath is a dungeon explored by the Forgotten..."           │
│                                                                         │
│ Level 4 and above are excluded from search (not yet unlocked)           │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       Step 4: Response Generation                       │
├─────────────────────────────────────────────────────────────────────────┤
│ Apply information disclosure rules:                                     │
│ - Allowed: Planet Lethe, Amnesia, the Forgotten, Narga Alliance,        │
│            Kadath Dungeon                                               │
│ - Restricted: Origin of Dimensium, Ancient Beings, Satra's identity     │
│ - When asked restricted info: "The time has not yet come."              │
│                                                                         │
│ LLM Response:                                                           │
│ {                                                                       │
│   "thought": "A basic question. I can tell them this much.",            │
│   "text": "Hmm, curious about this place? Lethe is a planet where       │
│           memory and oblivion intertwine...",                           │
│   "emotion": 6,                                                         │
│   "info_revealed": true                                                 │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "text": "Hmm, curious about this place? Lethe is a planet where       │
│           memory and oblivion intertwine...",                           │
│   "emotion": 6,                                                         │
│   "scenarioLevel": 3,                                                   │
│   "infoRevealed": true                                                  │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Heroine-to-Heroine Conversation Generation (`POST /api/npc/heroine-conversation/generate`)

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "playerId": "player_10001",                                           │
│   "heroine1Id": 1,                                                      │
│   "heroine2Id": 2,                                                      │
│   "situation": null,    <- Auto-generated if null                       │
│   "turnCount": 10                                                       │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       Step 1: Situation Generation                      │
├─────────────────────────────────────────────────────────────────────────┤
│ If situation is null, auto-generate with LLM:                           │
│                                                                         │
│ Generated situation:                                                    │
│ "Celephais Guild lounge. Letia is polishing her sword by the window,    │
│  and Lupames has just walked in after eating lunch."                    │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Step 2: Load Personas                           │
├─────────────────────────────────────────────────────────────────────────┤
│ Loaded from heroine_persona.yaml:                                       │
│                                                                         │
│ Letia (ID=1):                                                           │
│ - Personality: Values principles and discipline, stiff                  │
│ - Speech Style: Formal / polite speech                                  │
│ - Relationship to Lupames: Rival and comrade                            │
│                                                                         │
│ Lupames (ID=2):                                                         │
│ - Personality: Passionate, proactive                                    │
│ - Speech Style: Casual / informal speech                                │
│ - Relationship to Letia: Annoyingly strong, yet trustworthy             │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Step 3: Generate Conversation                      │
├─────────────────────────────────────────────────────────────────────────┤
│ LLM generates a dialogue between the two characters:                    │
│                                                                         │
│ [                                                                       │
│   {"speaker_id": 2, "speaker_name": "Lupames",                          │
│    "text": "Hey, Letia! What are you doing?", "emotion": 1},            │
│   {"speaker_id": 1, "speaker_name": "Letia",                            │
│    "text": "...Can't you tell by looking? I'm polishing my sword.",     │
│    "emotion": 0},                                                       │
│   {"speaker_id": 2, "speaker_name": "Lupames",                          │
│    "text": "Oh, right! Did you eat? Aren't you hungry?", "emotion": 1}, │
│   ...                                                                   │
│ ]                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│              Step 4: Save to DB (npc_npc_checkpoints + memories)        │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. npc_npc_checkpoints (Checkpoint - Sync):                             │
│    - player_id: "player_10001"                                          │
│    - heroine_id_1: 1, heroine_id_2: 2  <- Normalized as (min, max)      │
│    - conversation: Store full conversation JSON                         │
│    - turn_count: 10                                                     │
│                                                                         │
│ 2. npc_npc_memories (Long-Term Memory - Background):                    │
│    - Extract only important facts via LLM (GPT-5-mini)                  │
│    - Includes speaker_id and subject_id                                 │
│    - Supports 4-factor hybrid search                                    │
│                                                                         │
│ 3. Save Redis Session (Sync):                                           │
│    - Key: "npc_npc_session:{player_id}:{min_id}:{max_id}"               │
│    - Used for recent conversation / interrupt handling                  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "id": "uuid-xxxx",                                                    │
│   "player_id": "player_10001",                                          │
│   "heroine_id_1": 1,                                                    │
│   "heroine_id_2": 2,                                                    │
│   "situation": "Resting in the guild lounge",                           │
│   "conversation": [                                                     │
│     {"speaker_id": 2, "speaker_name": "Lupames",                        │
│      "text": "Hey, Letia! What are you doing?", "emotion": 1},          │
│     {"speaker_id": 1, "speaker_name": "Letia",                          │
│      "text": "...Can't you tell by looking? I'm polishing my sword.",   │
│      "emotion": 0}                                                      │
│   ],                                                                    │
│   "turn_count": 10,                                                     │
│   "timestamp": "2025-11-28T12:00:00"                                    │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Guild Enter/Leave and Automated NPC Conversations

### Guild Enter (`POST /api/npc/guild/enter`)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ { "playerId": "10001" }                                                 │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Step 1: Save Guild State to Redis                    │
├─────────────────────────────────────────────────────────────────────────┤
│ Key: "guild:10001"                                                      │
│ Value: {"in_guild": true, "entered_at": "2025-11-29T10:00:00"}          │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Step 2: Start Background Task                      │
├─────────────────────────────────────────────────────────────────────────┤
│ while player is in the guild:                                           │
│   1. Randomly select 2 heroines (e.g., Letia, Lupames)                  │
│   2. Register active NPC conversation in Redis                          │
│      Key: "npc_conv:10001"                                              │
│      Value: {"active": true, "npc1_id": 1, "npc2_id": 2, ...}           │
│   3. Generate conversation and save to npc_npc_memories                 │
│   4. Wait 30-60 seconds                                                 │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "success": true,                                                      │
│   "message": "Entered the guild. NPC conversations will begin."         │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### Conversation Interrupt Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│             Situation: Letia and Lupames Are in Conversation            │
├─────────────────────────────────────────────────────────────────────────┤
│ Redis "npc_conv:10001":                                                 │
│ {"active": true, "npc1_id": 1, "npc2_id": 2, "started_at": "..."}       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│               User Requests a Chat with Letia (ID=1)                    │
├─────────────────────────────────────────────────────────────────────────┤
│ POST /api/npc/heroine/chat/sync                                         │
│ {"playerId": "10001", "heroineId": 1, "text": "Hey Letia"}              │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     Interrupt Check and Handling                        │
├─────────────────────────────────────────────────────────────────────────┤
│ is_heroine_in_conversation(10001, 1) -> True                            │
│                                                                         │
│ Because Letia (ID=1) is currently participating in an NPC conversation: │
│ -> Call stop_npc_conversation(10001)                                    │
│ -> Delete Redis "npc_conv:10001"                                        │
│ -> Letia-Lupames conversation is interrupted                            │
│                                                                         │
│ Interrupt handling steps:                                               │
│ 1. Truncate checkpoint: delete turns after interruptedTurn in           │
│    npc_npc_checkpoints                                                  │
│ 2. Invalidate long-term memory: set invalid_at for turns after          │
│    interruptedTurn in npc_npc_memories                                  │
│ 3. Truncate Redis session: delete turns after interruptedTurn from the  │
│    conversation buffer                                                  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Proceed with User-Letia Dialogue                     │
├─────────────────────────────────────────────────────────────────────────┤
│ (Continue normal heroine chat flow)                                     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Guild Leave (`POST /api/npc/guild/leave`)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ { "playerId": "10001" }                                                 │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           Processing Steps                              │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. Back up active NPC conversation info                                 │
│ 2. Delete Redis "guild:10001"                                           │
│ 3. Delete Redis "npc_conv:10001"                                        │
│ 4. Cancel background task                                               │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "success": true,                                                      │
│   "message": "Left the guild. NPC conversations have been stopped.",    │
│   "activeConversation": {"npc1_id": 1, "npc2_id": 2, ...}               │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Data Storage Summary

| Storage | Purpose | Data Type |
|-------|------|-----------|
| **Redis** | Hot Storage | Current session (conversation buffer, state, recent keywords, NPC-NPC session) |
| **user_memories** | User-NPC Long-Term Memory | Player-NPC conversations (4-factor hybrid search) |
| **npc_npc_checkpoints** | NPC-NPC Checkpoint | Full conversation logs (for interrupt handling) |
| **npc_npc_memories** | NPC-NPC Long-Term Memory | Stores only important facts (4-factor hybrid search) |
| **heroine_scenarios** | Scenario DB | Heroine scenarios (hybrid search) |
| **session_checkpoint** | Session Checkpoint | Raw conversation text, state (including `player_known_name`), summary list |

### Structure by Storage

| Storage | Table/Columns | Purpose |
|--------|------------|------|
| **user_memories** | speaker, subject, content_type, keywords, embedding | User-NPC conversations (4-factor hybrid, content+keywords embedding) |
| **npc_npc_checkpoints** | player_id, heroine_id_1, heroine_id_2, conversation | Full NPC-NPC conversation records |
| **npc_npc_memories** | speaker_id, subject_id, content_type | NPC-NPC long-term memory (4-factor hybrid) |
| **session_checkpoint** | state (including player_known_name), summary_list, conversation | Session checkpoint, summaries, player name |

### Search Scope (During Heroine Chat)

```
User Question -> Heroine Search
                   │
                   ├── 1. Search user_memories (User-NPC conversations) - 4-factor hybrid
                   │      └── Score = Recency + Importance + Relevance + Keyword
                   │      └── "Player said they like food" (includes speaker, subject)
                   │
                   ├── 2. Search npc_npc_memories (NPC-NPC memories) - 4-factor hybrid
                   │      └── Search by player_id + heroine_id_1/2
                   │      └── "Talked about food with Lupames" (includes speaker_id, subject_id)
                   │
                   └── 3. heroine_scenarios (Unlocked scenarios)
                          └── Filtered based on memoryProgress
```

---

## 7. State Calculation Logic

### Affection Change

```
INPUT: user message, current affection, recent_used_keywords
                │
                ▼
┌────────────────────────────────────┐
│ Check Favorite Keywords            │
│ (freedom, food, ordinary, etc.)    │
├────────────────────────────────────┤
│ Same keyword used within 5 turns?  │
│   [Yes] -> Repeat! No change       │
│   [No]  -> +10                     │
└─────────────────┬──────────────────┘
                  │
                  ▼
┌────────────────────────────────────┐
│ Check Trauma Keywords              │
│ (Salem, noble, death, etc.)        │
│ -> -10 if detected                 │
└─────────────────┬──────────────────┘
                  │
                  ▼
┌────────────────────────────────────┐
│ Romance-Related Analysis           │
│ Positive: +5 / Negative: -5        │
└─────────────────┬──────────────────┘
                  │
                  ▼
OUTPUT: (new affection, used keywords)

* Keyword repetition prevention example:
  Turn 1: "food"    -> +10 (first use)
  Turn 2: "food"    -> 0   (repeated, ignored)
  Turn 3: "freedom" -> +10 (different keyword)
  Turn 4: "food"    -> 0   (still within 5 turns)
  Turn 5: "food"    -> 0   (still within 5 turns)
  Turn 6: "food"    -> +10 (5 turns elapsed, reusable)
```

### Memory Progress (`MemoryProgress`) Update

```
INPUT: new_affection, current_progress, affection_delta
                │
                ▼
┌───────────────────────────────────┐
│ Condition 1: affection_delta > 0? │
└─────────────────┬─────────────────┘
                  │
          ┌───────┴───────┐
          ▼               ▼
        [Yes]           [No]
          │               │
          ▼               ▼
┌─────────────────────┐  ┌───────────────┐
│ Condition 2:        │  │ No change     │
│ new_affection >     │  │               │
│ current_progress?   │  │               │
└──────────┬──────────┘  └───────────────┘
           │
      ┌────┴────┐
      ▼         ▼
    [Yes]     [No]
      │         │
      ▼         ▼
┌─────────────────────────┐  ┌───────────────┐
│ old >= progress?        │  │ No change     │
│                         │  │               │
│ [Yes] Apply full delta  │  │               │
│ [No]  Apply excess only │  │               │
└─────────────────────────┘  └───────────────┘

Example 1: old=50, progress=30, delta=2, new=52
  - new(52) > progress(30) ✓
  - old(50) >= progress(30) -> apply full delta
  -> memoryProgress = 30 + 2 = 32

Example 2: old=40, progress=47, delta=10, new=50
  - new(50) > progress(47) ✓
  - old(40) < progress(47) -> apply excess only
  - excess = new(50) - progress(47) = 3
  -> memoryProgress = 47 + 3 = 50

Example 3: old=30, progress=50, delta=10, new=40
  - new(40) <= progress(50) ✗
  -> memoryProgress = 50 (no change)

Example 4: affection 60 -> 55, memoryProgress 60
  - delta = -5 (decrease)
  -> memoryProgress = 60 (no change)

* Important: memoryProgress never decreases
* Important: memoryProgress cannot exceed 100
```

---

## 8. User-NPC Long-Term Memory 4-Factor Hybrid Search

```
Score = (w_recency × Recency) + (w_importance × Importance) + (w_relevance × Relevance) + (w_keyword × Keyword)

┌─────────────────────────────────────────────────────────────────────────┐
│                         Default Search Weights                          │
├─────────────────────────────────────────────────────────────────────────┤
│ | Factor     | Weight | Calculation                  | Example        | │
│ |------------|--------|------------------------------|----------------| │
│ | Recency    | 0.15   | exp(-days / 30)              | 7 days ago=0.79| │
│ | Importance | 0.15   | importance / 10              | 7/10 = 0.70    | │
│ | Relevance  | 0.50   | Cosine Similarity (pgvector) | 0.85           | │
│ | Keyword    | 0.20   | Normalized BM25 (PGroonga)   | 0.92           | │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                       user_memories Table Schema                        │
├─────────────────────────────────────────────────────────────────────────┤
│ | Column       | Type         | Description                           | │
│ |--------------|--------------|---------------------------------------| │
│ | player_id    | TEXT         | Player ID                             | │
│ | heroine_id   | TEXT         | Heroine ID (letia, lupames, roco,     | │
│ |              |              |             sage)                     | │
│ | speaker      | TEXT         | Speaker (user, letia, lupames, roco)  | │
│ | subject      | TEXT         | Subject (user, letia, world, etc.)    | │
│ | content      | TEXT         | Extracted fact content                | │
│ | keywords     | TEXT[]       | Subject/object/relation/topic +       | │
│ |              |              | parent categories                     | │
│ | content_type | TEXT         | preference, trait, event, opinion etc.| │
│ | embedding    | VECTOR(1536) | Embedding of content + keywords       | │
│ | importance   | INT (1-10)   | Importance score                      | │
│ | valid_at     | TIMESTAMPTZ  | Timestamp when fact became valid      | │
│ | invalid_at   | TIMESTAMPTZ  | Timestamp invalidated (NULL=valid)    | │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                        Fact Extraction Examples                         │
├─────────────────────────────────────────────────────────────────────────┤
│ | Dialogue                          | speaker | subject | content     | │
│ |-----------------------------------|---------|---------|-------------| │
│ | Player: "I like cats"             | user    | user    | Likes cats  | │
│ | Letia: "I like cats too"          | letia   | letia   | Likes cats  | │
│ | Letia: "You're a warm person"     | letia   | user    | Warm person | │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                     Player Name Extraction Examples                     │
├─────────────────────────────────────────────────────────────────────────┤
│ | Dialogue          | content_type | content               | player_name│
│ |-------------------|--------------|-----------------------|------------|
│ | "I'm Minsu"       | personal     | Mentor's name is Minsu| Minsu      │
│ | "Call me Minsu"   | personal     | Mentor's name is Minsu| Minsu      │
│ | "My name is Kim"  | personal     | Mentor's name is Kim  | Kim        │
│                                                                         │
│ * LLM directly extracts the name into the player_name field during fact │
│   extraction                                                            │
│ * When a name is detected, it is saved to Redis session + Supabase      │
│   checkpoint                                                            │
│ * Subsequent prompts use the player's name instead of "Mentor"          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. NPC-to-NPC Memory Hybrid Scoring (`npc_npc_memories`)

```
Score = (w_recency × Recency) + (w_importance × Importance) + (w_relevance × Relevance) + (w_keyword × Keyword)

┌─────────────────────────────────────────────────────────────────────────┐
│                              Search Query                               │
├─────────────────────────────────────────────────────────────────────────┤
│ search_npc_npc_memories_hybrid(                                         │
│   player_id="player_10001",                                             │
│   heroine_id_1=1, heroine_id_2=2,   <- Normalized as (min, max)         │
│   query="food"                                                          │
│ )                                                                       │
│ -> Search relevant memories from Letia(1)-Lupames(2) conversations      │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Score Calculation (4-Factor Hybrid)                  │
├─────────────────────────────────────────────────────────────────────────┤
│ Memory 1: "Talked about food with Lupames"                              │
│   - Recency: exp(-days/30) = 0.98 (2 hours ago)                         │
│   - Importance: 7/10 = 0.70                                             │
│   - Relevance: cosine_similarity = 0.85                                 │
│   - Keyword: Normalized BM25 = 0.90                                     │
│   - Total: Weighted sum                                                 │
│                                                                         │
│ Memory 2: "Lupames suggested training together"                         │
│   - Recency: exp(-days/30) = 0.62 (2 days ago)                          │
│   - Importance: 5/10 = 0.50                                             │
│   - Relevance: cosine_similarity = 0.30                                 │
│   - Keyword: Normalized BM25 = 0.20                                     │
│   - Total: Weighted sum                                                 │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Results (Descending by Score)                        │
├─────────────────────────────────────────────────────────────────────────┤
│ 1. "Talked about food with Lupames" (speaker_id=2, subject_id=1)        │
│ 2. "Lupames suggested training together" (speaker_id=2, subject_id=1)   │
└─────────────────────────────────────────────────────────────────────────┘

* User-NPC memories use 4-factor hybrid search on the user_memories table
* NPC-NPC long-term memories extract and store only important facts via
  LLM (GPT-5-mini) in the background
```

---

## 10. TTS Voice Endpoint Data Flow

### 10.1 Why Use Base64 Encoding?

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        WAV vs. Base64 Comparison                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [Direct WAV Binary Transfer]                                           │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Drawbacks:                                                        │  │
│  │ - Cannot embed binary data inside a JSON response                 │  │
│  │ - Requires separate requests for text + state + audio             │  │
│  │ - Requires complex handling such as multipart/form-data           │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  [Base64-Encoded Transfer] - Adopted                                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Advantages:                                                       │  │
│  │ - Can be embedded as a string inside a JSON response              │  │
│  │ - Sends text + state + audio together in a single JSON payload    │  │
│  │ - Easy to decode in Unreal Engine                                 │  │
│  │ - Avoids encoding issues during transmission                      │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Heroine Chat + Voice (`POST /api/npc/heroine/chat/sync/voice`)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "playerId": "10001",                                                  │
│   "heroineId": 1,                                                       │
│   "text": "How are you feeling today?"                                  │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                 Step 1: Execute Standard Chat Logic                     │
├─────────────────────────────────────────────────────────────────────────┤
│ Call heroine_agent.generate_response_sync()                             │
│                                                                         │
│ Result:                                                                 │
│ {                                                                       │
│   "text": "...What? Why are you asking something like that all of a     │
│           sudden?",                                                     │
│   "emotion": 0,                                                         │
│   "emotion_intensity": 1.0,    <- Auto-generated by LLM                 │
│   "affection": 52,                                                      │
│   "sanity": 100,                                                        │
│   "memoryProgress": 32                                                  │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│             Step 2: Generate TTS Audio (Typecast API)                   │
├─────────────────────────────────────────────────────────────────────────┤
│ Call TypecastTTSService.text_to_speech()                                │
│                                                                         │
│ Inputs:                                                                 │
│ - text: "...What? Why are you asking something like that all of a       │
│         sudden?"                                                        │
│ - npc_id: 1 (Letia) -> voice: "Mio"                                     │
│ - emotion: 0 (neutral) -> emotion_preset: "neutral"                     │
│ - emotion_intensity: 1.0                                                │
│                                                                         │
│ Typecast API Response: WAV binary (audio_bytes)                         │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        Step 3: Base64 Encoding                          │
├─────────────────────────────────────────────────────────────────────────┤
│ audio_base64 = base64.b64encode(audio_bytes).decode("utf-8")            │
│                                                                         │
│ Result: "UklGRv4qAABXQVZFZm10IBAAAA..."  (string)                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   Step 4: Local Storage (Background)                    │
├─────────────────────────────────────────────────────────────────────────┤
│ Saved via BackgroundTasks without impacting response latency            │
│                                                                         │
│ Save path: audio_logs/2025-12-18/heroine_chat/heroine_retia/            │
│            {timestamp}_{playerId}_e{emotion}.wav                        │
│                                                                         │
│ Metadata (.txt): NPC name, emotion, text content                        │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "text": "...What? Why are you asking something like that all of a     │
│           sudden?",                                                     │
│   "emotion": 0,                                                         │
│   "emotion_intensity": 1.0,                                             │
│   "affection": 52,                                                      │
│   "sanity": 100,                                                        │
│   "memoryProgress": 32,                                                 │
│   "audio_base64": "UklGRv4qAABXQVZFZm10IBAAAA..."                       │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.3 Heroine-to-Heroine Conversation + Voice (`POST /api/npc/heroine-conversation/generate/voice`)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                 INPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "playerId": "player_10001",                                           │
│   "heroine1Id": 1,                                                      │
│   "heroine2Id": 2,                                                      │
│   "situation": null,                                                    │
│   "turnCount": 3                                                        │
│ }                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│             Step 1: Generate Conversation (Standard Logic)              │
├─────────────────────────────────────────────────────────────────────────┤
│ Call heroine_heroine_agent.generate_and_save_conversation()             │
│                                                                         │
│ Result (conversation array):                                            │
│ [                                                                       │
│   {"speaker_id": 1, "speaker_name": "Letia",                            │
│    "text": "...What are you doing.", "emotion": 0,                      │
│    "emotion_intensity": 1.0},                                           │
│   {"speaker_id": 2, "speaker_name": "Lupames",                          │
│    "text": "Hey~ I was just bored!", "emotion": 1,                      │
│    "emotion_intensity": 1.5},                                           │
│   {"speaker_id": 1, "speaker_name": "Letia",                            │
│    "text": "You're being noisy.", "emotion": 4,                         │
│    "emotion_intensity": 0.8}                                            │
│ ]                                                                       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│              Step 2: Generate TTS per Turn (Sequential)                 │
├─────────────────────────────────────────────────────────────────────────┤
│ for turn in conversation:                                               │
│                                                                         │
│ Turn 1: speaker=Letia(1), voice=Mio                                     │
│   -> text: "...What are you doing." -> TTS -> audio_bytes_1 -> base64_1 │
│                                                                         │
│ Turn 2: speaker=Lupames(2), voice=Sora                                  │
│   -> text: "Hey~ I was just bored!" -> TTS -> audio_bytes_2 -> base64_2 │
│                                                                         │
│ Turn 3: speaker=Letia(1), voice=Mio                                     │
│   -> text: "You're being noisy." -> TTS -> audio_bytes_3 -> base64_3    │
│                                                                         │
│ * Individual TTS is generated per turn using that speaker's voice       │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   Step 3: Local Storage (Background)                    │
├─────────────────────────────────────────────────────────────────────────┤
│ Save an individual WAV file for each turn (for feedback/review)         │
│                                                                         │
│ audio_logs/2025-12-18/heroine_conversation/                             │
│   heroine_retia/201453_623925_6_e0.wav                                  │
│   heroine_retia/201453_623925_6_e0.txt                                  │
│   heroine_lupames/201453_625776_6_e1.wav                                │
│   heroine_lupames/201453_625776_6_e1.txt                                │
│   ...                                                                   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                                OUTPUT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│ {                                                                       │
│   "id": "uuid-xxxx",                                                    │
│   "heroine1_id": 1,                                                     │
│   "heroine2_id": 2,                                                     │
│   "situation": "Auto-generated situation",                              │
│   "conversation": [                                                     │
│     {"speaker_id": 1, "speaker_name": "Letia",                          │
│      "text": "...What are you doing.", "emotion": 0,                    │
│      "emotion_intensity": 1.0,                                          │
│      "audio_base64": "UklGRv..."},     <- Turn 1 audio                  │
│     {"speaker_id": 2, "speaker_name": "Lupames",                        │
│      "text": "Hey~ I was just bored!", "emotion": 1,                    │
│      "emotion_intensity": 1.5,                                          │
│      "audio_base64": "UklGRv..."},     <- Turn 2 audio                  │
│     {"speaker_id": 1, "speaker_name": "Letia",                          │
│      "text": "You're being noisy.", "emotion": 4,                       │
│      "emotion_intensity": 0.8,                                          │
│      "audio_base64": "UklGRv..."}      <- Turn 3 audio                  │
│   ],                                                                    │
│   "importance_score": 5,                                                │
│   "timestamp": "2025-12-18T10:30:00"                                    │
│ }                                                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.4 Voice Mapping (Typecast Voice)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      NPC -> Typecast Voice Mapping                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ NPC ID │ Name    │ Typecast Voice │ Characteristics               │  │
│  ├────────┼─────────┼────────────────┼───────────────────────────────┤  │
│  │ 0      │ Satra   │ Yubin          │ Mysterious and calm voice     │  │
│  │ 1      │ Letia   │ Mio            │ Cold and blunt voice          │  │
│  │ 2      │ Lupames │ Sora           │ Lively and bright voice       │  │
│  │ 3      │ Roco    │ Saeron         │ Innocent and cute voice       │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Emotion -> Typecast Preset Mapping                                │  │
│  ├───────────────────────────────────────────────────────────────────┤  │
│  │ 0 (neutral)    -> "normal"                                        │  │
│  │ 1 (joy)        -> "happy"                                         │  │
│  │ 2 (fun)        -> "happy" + intensity adjustment                  │  │
│  │ 3 (sorrow)     -> "sad"                                           │  │
│  │ 4 (angry)      -> "angry"                                         │  │
│  │ 5 (surprise)   -> "surprised"                                     │  │
│  │ 6 (mysterious) -> "normal" (no dedicated preset for mysterious)   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.5 Base64 -> WAV Conversion Utility

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    src/tools/audio/base64_to_wav.py                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Usage 1: Direct use in Python code                                     │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ from src.tools.audio.base64_to_wav import save_base64_as_wav      │  │
│  │                                                                   │  │
│  │ save_base64_as_wav(response["audio_base64"], "output.wav")        │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Usage 2: Extract from a JSON file via CLI                              │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ python -m src.tools.audio.base64_to_wav --file response.json ./out│  │
│  │                                                                   │  │
│  │ Output:                                                           │  │
│  │ - conversation_turn_1_Letia.wav                                   │  │
│  │ - conversation_turn_2_Lupames.wav                                 │  │
│  │ - ...                                                             │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Usage 3: Convert a Base64 string directly                              │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ python -m src.tools.audio.base64_to_wav "UklGRv..." output.wav    │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Port Information

| Service | Port |
|-------|------|
| **FastAPI (NPC API)** | **8090** |
| Redis | 6379 |
| PostgreSQL (Local Docker) | 5435 |
| Supabase | Cloud |
