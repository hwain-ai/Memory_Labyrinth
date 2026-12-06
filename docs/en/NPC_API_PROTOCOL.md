# NPC API Protocol Documentation

> **Language:** [한국어](../NPC_API_PROTOCOL.md) | English

This document defines the communication protocol between Unreal Engine and the NPC system.

**Base URL**: `http://localhost:8090`

---

## Table of Contents

1. [Login/Session](#1-loginsession)
2. [Heroine Chat](#2-heroine-chat)
3. [Grand Sage Chat](#3-grand-sage-chat)
4. [Heroine-to-Heroine Conversation](#4-heroine-to-heroine-conversation)
5. [Guild System](#5-guild-system)
6. [TTS Voice Endpoints](#6-tts-voice-endpoints)
7. [Call Flow Diagrams](#7-call-flow-diagrams)
8. [Session/Debug API](#8-sessiondebug-api)
9. [Error Responses](#9-error-responses)
10. [Protocol Summary Table](#10-protocol-summary-table)

---

## 1. Login/Session

### POST /api/npc/login

Called **only once** upon game login. Initializes all NPC sessions for the player.

> **Player Name Memory Feature**: When a player reveals their name during conversation (e.g., "I'm Minsu", "Call me Minsu"), the NPC remembers the name and uses it in subsequent conversations. The name persists even after a server restart.

#### Request

```json
{
    "playerId": "10001",
    "scenarioLevel": 3,
    "heroines": [
        {
            "heroineId": 1,
            "affection": 45,
            "memoryProgress": 30,
            "sanity": 80
        },
        {
            "heroineId": 2,
            "affection": 60,
            "memoryProgress": 50,
            "sanity": 100
        },
        {
            "heroineId": 3,
            "affection": 25,
            "memoryProgress": 20,
            "sanity": 90
        }
    ]
}
```

**Request Fields:**

| Field | Type | Description |
|-------|------|-------------|
| playerId | string | Unique player ID |
| scenarioLevel | int | Current scenario level (1-10) |
| heroines | array | Array of heroine state objects |
| heroines[].heroineId | int | Heroine ID (1=Letia, 2=Lupames, 3=Roco) |
| heroines[].affection | int | Affection (0-100) |
| heroines[].memoryProgress | int | Memory progress (0-100) |
| heroines[].sanity | int | Sanity (0-100) |

#### Response

```json
{
    "success": true,
    "message": "Session initialized successfully"
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| success | bool | Whether the operation succeeded |
| message | string | Result message |

---

## 2. Heroine Chat

### POST /api/npc/heroine/chat/sync

Chat with a heroine. Returns the **complete response all at once**.

> When storing memories, the LLM extracts content+keywords (JSON) and writes them to the DB along with the keywords array (including upper-level categories), while embeddings are generated as "content (Keywords: ...)". Search inspects both content and keywords together via PGroonga.

#### Request

```json
{
    "playerId": "10001",
    "heroineId": 1,
    "text": "Hey, how are you feeling today?"
}
```

**Request Fields:**

| Field | Type | Description |
|-------|------|-------------|
| playerId | string | Player ID |
| heroineId | int | ID of the heroine to chat with |
| text | string | Player message |

#### Response

```json
{
    "text": "...Not great.",
    "emotion": 0,
    "affection": 50,
    "sanity": 85,
    "memoryProgress": 35
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| text | string | NPC response text |
| emotion | int | Emotion state (0-6) |
| affection | int | Updated affection |
| sanity | int | Updated sanity |
| memoryProgress | int | Updated memory progress |

---

### Heroine IDs

| ID | Name | Personality |
|----|------|-------------|
| 1 | Letia | Cold and blunt, casual speech (banmal) |
| 2 | Lupames | Lively and boisterous, casual speech (banmal) |
| 3 | Roco | Innocent and childlike, polite speech (jondaetmal) |

---

### Emotion Types (`emotion`)

| Integer Value | String | Description |
|---------------|--------|-------------|
| 0 | neutral | Calm / Neutral |
| 1 | joy | Joy |
| 2 | fun | Fun / Amusement |
| 3 | sorrow | Sorrow |
| 4 | angry | Anger |
| 5 | surprise | Surprise |
| 6 | mysterious | Mysterious |

> **Note**: In API responses, `emotion` is returned as an **integer (`int`)**.

---

## 3. Grand Sage Chat

### POST /api/npc/sage/chat/sync

Chat with Grand Sage Satra. Returns the complete response all at once.

#### Request

```json
{
    "playerId": "10001",
    "text": "Tell me about this world"
}
```

**Request Fields:**

| Field | Type | Description |
|-------|------|-------------|
| playerId | string | Player ID |
| text | string | Player message |

#### Response

```json
{
    "text": "Because of a substance called Dimensium, this world...",
    "emotion": 6,
    "scenarioLevel": 3,
    "infoRevealed": true
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| text | string | NPC response text |
| emotion | int | Emotion state (0-6) |
| scenarioLevel | int | Current scenario level |
| infoRevealed | bool | Whether information was revealed |

---

### Grand Sage Emotion Types

> **Note**: The Grand Sage uses the same unified emotion mapping as the heroines.

| Integer Value | String | Description |
|---------------|--------|-------------|
| 0 | neutral | Calm / Neutral |
| 1 | joy | Joy |
| 2 | fun | Fun / Amusement |
| 3 | sorrow | Sorrow |
| 4 | angry | Anger |
| 5 | surprise | Surprise |
| 6 | mysterious | Mysterious |

---

## 4. Heroine-to-Heroine Conversation

### POST /api/npc/heroine-conversation/generate

Generates a conversation between two heroines.

#### Request

```json
{
    "playerId": "player_10001",
    "heroine1Id": 1,
    "heroine2Id": 2,
    "situation": "Resting in the guild lounge",
    "turnCount": 10
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| playerId | string | Yes | Player ID |
| heroine1Id | int | Yes | First heroine ID |
| heroine2Id | int | Yes | Second heroine ID |
| situation | string | No | Situation description (auto-generated if omitted) |
| turnCount | int | No | Number of conversation turns (default: 10) |

#### Response

```json
{
    "id": "uuid-string",
    "heroine1_id": 1,
    "heroine2_id": 2,
    "content": "Letia: ...What are you doing.\nLupames: Oh, I was just bored...",
    "conversation": [
        {
            "speaker_id": 1,
            "speaker_name": "Letia",
            "text": "...What are you doing.",
            "emotion": 0
        },
        {
            "speaker_id": 2,
            "speaker_name": "Lupames",
            "text": "Oh, I came over because I was bored~",
            "emotion": 1
        }
    ],
    "importance_score": 5,
    "timestamp": "2025-01-15T10:30:00.000Z"
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique conversation ID (UUID) |
| heroine1_id | int | First heroine ID |
| heroine2_id | int | Second heroine ID |
| content | string | Full conversation text |
| conversation | array | Conversation turn array |
| conversation[].speaker_id | int | Speaking heroine ID |
| conversation[].speaker_name | string | Speaker name |
| conversation[].text | string | Dialogue line |
| conversation[].emotion | int | Emotion (0-6) |
| importance_score | int | Importance score (1-10) |
| timestamp | string | Creation timestamp (ISO 8601) |

---

### GET /api/npc/heroine-conversation

Retrieves stored heroine-to-heroine conversation logs.

#### Request (Query Parameters)

**Request Fields:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| player_id | string | Yes | Player ID |
| heroine1_id | int | No | First heroine ID |
| heroine2_id | int | No | Second heroine ID |
| limit | int | No | Maximum number of results to retrieve (default: 10) |

#### Response

```json
{
    "conversations": [
        {
            "id": "uuid-string",
            "agent_id": "conv_1_2",
            "content": "Letia: ...What are you doing.\nLupames: Oh, I was just bored...",
            "importance_score": 5,
            "metadata": {...},
            "created_at": "2025-01-15T10:30:00.000Z"
        }
    ]
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| conversations | array | Array of conversation records |
| conversations[].id | string | Unique conversation ID (UUID) |
| conversations[].agent_id | string | Agent ID (`conv_{smallerID}_{largerID}`) |
| conversations[].content | string | Full conversation text |
| conversations[].importance_score | int | Importance score (1-10) |
| conversations[].metadata | object | Metadata (situation, emotions, etc.) |
| conversations[].created_at | string | Creation timestamp (ISO 8601) |

---

### POST /api/npc/heroine-conversation/interrupt

Handles interruption of an NPC-to-NPC conversation. Called **when the user cuts into the middle of an ongoing NPC conversation**.

Any dialogue turns after `interruptedTurn` are treated as unknown to the NPCs.

#### Request

```json
{
    "playerId": "player_10001",
    "conversationId": "uuid-string",
    "interruptedTurn": 3,
    "heroine1Id": 1,
    "heroine2Id": 2
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| playerId | string | Yes | Player ID |
| conversationId | string | Yes | Conversation ID (UUID) |
| interruptedTurn | int | Yes | Turn where the user interrupted (only turns up to this turn remain valid) |
| heroine1Id | int | Yes | First heroine ID |
| heroine2Id | int | Yes | Second heroine ID |

#### Response (Success)

```json
{
    "success": true,
    "message": "Only conversation turns up to turn 3 are retained",
    "conversation_id": "uuid-string",
    "interrupted_turn": 3,
    "updated_memories": 2
}
```

**Response Fields (Success):**

| Field | Type | Description |
|-------|------|-------------|
| success | bool | Whether the operation succeeded (`true`) |
| message | string | Result message |
| conversation_id | string | Conversation ID |
| interrupted_turn | int | Interrupted turn number |
| updated_memories | int | Number of updated bidirectional NPC memories |

#### Response (Failure)

```json
{
    "success": false,
    "message": "Conversation not found",
    "conversation_id": "uuid-string"
}
```

**Response Fields (Failure):**

| Field | Type | Description |
|-------|------|-------------|
| success | bool | Whether the operation succeeded (`false`) |
| message | string | Error message |
| conversation_id | string | Conversation ID |

#### Usage Example

```
When a user interrupts at turn 3 of a 10-turn conversation:
- interruptedTurn = 3
- Only turns 1, 2, and 3 are retained
- Turns 4 and onward are deleted from the DB
- NPCs do not know anything spoken from turn 4 onward
```

---

## 5. Guild System

While the user is in the guild, NPCs automatically converse with one another.

### POST /api/npc/guild/enter

Enters the guild. **Background NPC-to-NPC conversations begin**.

#### Request

```json
{
    "playerId": "10001"
}
```

**Request Fields:**

| Field | Type | Description |
|-------|------|-------------|
| playerId | string | Player ID |

#### Response

```json
{
    "success": true,
    "message": "Entered the guild. NPC conversations will begin.",
    "activeConversation": null
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| success | bool | Whether the operation succeeded |
| message | string | Result message |
| activeConversation | object/null | Currently active NPC conversation (`null` if none) |

---

### POST /api/npc/guild/leave

Leaves the guild. **NPC-to-NPC conversations stop**.

#### Request

```json
{
    "playerId": "10001"
}
```

**Request Fields:**

| Field | Type | Description |
|-------|------|-------------|
| playerId | string | Player ID |

#### Response

```json
{
    "success": true,
    "message": "Left the guild. NPC conversations will stop.",
    "activeConversation": {
        "active": true,
        "npc1_id": 1,
        "npc2_id": 2,
        "started_at": "2025-01-15T10:30:00.000Z"
    }
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| success | bool | Whether the operation succeeded |
| message | string | Result message |
| activeConversation | object/null | Information about the NPC conversation active at the time of departure |
| activeConversation.active | bool | Whether the conversation is active |
| activeConversation.npc1_id | int | First NPC ID |
| activeConversation.npc2_id | int | Second NPC ID |
| activeConversation.started_at | string | Conversation start timestamp (ISO 8601) |

---

### GET /api/npc/guild/status/{player_id}

Queries the guild status.

#### Request (Path Parameter)

**Request Fields:**

| Parameter | Type | Description |
|-----------|------|-------------|
| player_id | string | Player ID |

#### Response

```json
{
    "in_guild": true,
    "active_conversation": {
        "active": true,
        "npc1_id": 1,
        "npc2_id": 2,
        "started_at": "2025-01-15T10:30:00.000Z"
    },
    "has_background_task": true
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| in_guild | bool | Whether the player is currently in the guild |
| active_conversation | object/null | Information about the currently active NPC conversation |
| active_conversation.active | bool | Whether the conversation is active |
| active_conversation.npc1_id | int | First NPC ID |
| active_conversation.npc2_id | int | Second NPC ID |
| active_conversation.started_at | string | Conversation start timestamp (ISO 8601) |
| has_background_task | bool | Whether a background task is currently running |

---

## 6. TTS Voice Endpoints

These are versions of the existing conversation endpoints that include **TTS audio (`audio_base64`)**.

### Why Base64 Instead of WAV Files?

| Reason | Description |
|--------|-------------|
| **JSON Compatibility** | Binary files cannot be embedded directly inside an HTTP JSON response |
| **Single Response** | Delivers text + state + audio together in a single JSON payload |
| **Unreal Compatibility** | Unreal Engine can decode Base64 and play it back immediately |
| **Transmission Stability** | Text-based format avoids binary encoding issues during transport |

### Base64 -> WAV Conversion

**Unreal Engine (C++):**

```cpp
// Decode Base64
TArray<uint8> WavData;
FBase64::Decode(AudioBase64String, WavData);

// Convert to USoundWave and play
USoundWave* SoundWave = NewObject<USoundWave>();
// ... Load WavData into SoundWave
```

**Python (Utility Script):**

```python
from src.tools.audio.base64_to_wav import save_base64_as_wav

# Save Base64 string as a WAV file
save_base64_as_wav(audio_base64_string, "output.wav")
```

---

### Voice Mapping (Typecast Voice per NPC)

| NPC ID | Name | Typecast Voice |
|--------|------|----------------|
| 0 | Satra (Grand Sage) | Yubin |
| 1 | Letia | Mio |
| 2 | Lupames | Sora |
| 3 | Roco | Saeron |

---

### POST /api/npc/heroine/chat/sync/voice

Chat with a heroine. Includes **text response + TTS voice**.

#### Request

```json
{
    "playerId": "10001",
    "heroineId": 1,
    "text": "Hey, how are you feeling today?"
}
```

**Request Fields:**

| Field | Type | Description |
|-------|------|-------------|
| playerId | string | Player ID |
| heroineId | int | ID of the heroine to chat with |
| text | string | Player message |

#### Response

```json
{
    "text": "...Not great.",
    "emotion": 0,
    "emotion_intensity": 1.0,
    "affection": 50,
    "sanity": 85,
    "memoryProgress": 35,
    "audio_base64": "UklGRv..."
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| text | string | NPC response text |
| emotion | int | Emotion state (0-6) |
| emotion_intensity | float | Emotion intensity (0.5-2.0, 1.0=normal) |
| affection | int | Updated affection |
| sanity | int | Updated sanity |
| memoryProgress | int | Updated memory progress |
| audio_base64 | string | WAV audio (Base64-encoded) |

---

### POST /api/npc/sage/chat/sync/voice

Chat with Grand Sage Satra. Includes **text response + TTS voice**.

#### Request

```json
{
    "playerId": "10001",
    "text": "Tell me about this world"
}
```

**Request Fields:**

| Field | Type | Description |
|-------|------|-------------|
| playerId | string | Player ID |
| text | string | Player message |

#### Response

```json
{
    "text": "Because of a substance called Dimensium, this world...",
    "emotion": 6,
    "emotion_intensity": 1.2,
    "scenarioLevel": 3,
    "infoRevealed": true,
    "audio_base64": "UklGRv..."
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| text | string | NPC response text |
| emotion | int | Emotion state (0-6) |
| emotion_intensity | float | Emotion intensity (0.5-2.0, 1.0=normal) |
| scenarioLevel | int | Current scenario level |
| infoRevealed | bool | Whether information was revealed |
| audio_base64 | string | WAV audio (Base64-encoded) |

---

### POST /api/npc/heroine-conversation/generate/voice

Generates a conversation between two heroines. **Each turn includes its own individual TTS audio**.

#### Request

```json
{
    "playerId": "player_10001",
    "heroine1Id": 1,
    "heroine2Id": 2,
    "situation": "Resting in the guild lounge",
    "turnCount": 10
}
```

**Request Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| playerId | string | Yes | Player ID |
| heroine1Id | int | Yes | First heroine ID |
| heroine2Id | int | Yes | Second heroine ID |
| situation | string | No | Situation description (auto-generated if omitted) |
| turnCount | int | No | Number of conversation turns (default: 10) |

#### Response

```json
{
    "id": "uuid-string",
    "heroine1_id": 1,
    "heroine2_id": 2,
    "situation": "Resting in the guild lounge",
    "conversation": [
        {
            "speaker_id": 1,
            "speaker_name": "Letia",
            "text": "...What are you doing.",
            "emotion": 0,
            "emotion_intensity": 1.0,
            "audio_base64": "UklGRv..."
        },
        {
            "speaker_id": 2,
            "speaker_name": "Lupames",
            "text": "Oh, I came over because I was bored~",
            "emotion": 1,
            "emotion_intensity": 1.5,
            "audio_base64": "UklGRv..."
        }
    ],
    "importance_score": 5,
    "timestamp": "2025-01-15T10:30:00.000Z"
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique conversation ID (UUID) |
| heroine1_id | int | First heroine ID |
| heroine2_id | int | Second heroine ID |
| situation | string | Conversation situation |
| conversation | array | Conversation turn array (each turn includes audio) |
| conversation[].speaker_id | int | Speaking heroine ID |
| conversation[].speaker_name | string | Speaker name |
| conversation[].text | string | Dialogue line |
| conversation[].emotion | int | Emotion (0-6) |
| conversation[].emotion_intensity | float | Emotion intensity (0.5-2.0) |
| conversation[].audio_base64 | string | WAV audio (Base64-encoded) |
| importance_score | int | Importance score (1-10) |
| timestamp | string | Creation timestamp (ISO 8601) |

---

### Emotion Intensity (`emotion_intensity`)

Adjusts the intensity of emotional expression in TTS voice synthesis. Maps to the `emotion_intensity` parameter of the Typecast API.

| Value | Meaning | Example |
|-------|---------|---------|
| 0.5 | Weak emotion | Slightly happy |
| 1.0 | Normal (default) | Standard emotional expression |
| 1.5 | Strong emotion | Very happy |
| 2.0 | Extremely strong emotion | Overjoyed and cheering |

> **Note**: The LLM analyzes the conversation context and automatically determines `emotion_intensity`.

---

## 7. Call Flow Diagrams

### 7-1. Basic Flow

```
[Game Start]
    |
    v
POST /api/npc/login  (once)
    |
    v
[Enter Guild]
    |
    v
POST /api/npc/guild/enter
    |
    +---> [Background] Automatic NPC-to-NPC conversation (every 30-60s)
    |
    v
[Chat with Heroine]
    |
    v
POST /api/npc/heroine/chat/sync
    |
    +---> Automatically interrupts if the heroine is in an NPC-to-NPC conversation
    |
    v
[Chat with Grand Sage]
    |
    v
POST /api/npc/sage/chat/sync
    |
    v
[Leave Guild]
    |
    v
POST /api/npc/guild/leave
    |
    +---> Stops background NPC-to-NPC conversations
```

### 7-2. NPC-NPC Conversation Interrupt Flow

Flow when the user cuts into the middle of an ongoing NPC-to-NPC conversation.

```
[Unreal] Request NPC conversation
    |
    v
POST /api/npc/heroine-conversation/generate
    |
    v
[Server] Generate 10-turn conversation + save to DB
    |
    v
Response: { "id": "uuid-xxx", "conversation": [...] }
    |
    v
[Unreal] Store id (uuid) and play dialogue sequentially to the user
    |
    v
[User] Interrupts NPC conversation at turn 3 and talks to a heroine
    |
    v
[Unreal] Identify interrupted turn (3)
    |
    v
POST /api/npc/heroine-conversation/interrupt
    {
        "conversationId": "uuid-xxx",  // Stored id
        "interruptedTurn": 3,          // Interrupted turn
        "heroine1Id": 1,
        "heroine2Id": 2
    }
    |
    v
[Server] 3-step invalidation process
    1. Delete turns 4 and onward from npc_npc_checkpoints
    2. Set invalid_at on memories from turns 4 and onward in npc_npc_memories
    3. Delete turns 4 and onward from the conversation buffer in the Redis session
    |
    v
[Result] NPCs only remember turns 1, 2, and 3
         Even if the user asks "What were you talking about?", they do not know turns 4+
```

---

## 8. Session/Debug API

### GET /api/npc/session/{player_id}/{npc_id}

Retrieves session information for a specific NPC. (For debugging)

#### Request (Path Parameters)

**Request Fields:**

| Parameter | Type | Description |
|-----------|------|-------------|
| player_id | string | Player ID |
| npc_id | int | NPC ID (0=Grand Sage, 1=Letia, 2=Lupames, 3=Roco) |

#### Response (Heroine Session)

```json
{
    "player_id": 10001,
    "npc_id": 1,
    "npc_type": "heroine",
    "conversation_buffer": [
        {"role": "user", "content": "Hi"},
        {"role": "assistant", "content": "...What is it."}
    ],
    "short_term_summary": "",
    "summary_list": [],
    "turn_count": 5,
    "last_summary_at": null,
    "recent_used_keywords": ["food"],
    "state": {
        "affection": 50,
        "sanity": 100,
        "memoryProgress": 30,
        "emotion": 0,
        "player_known_name": "Minsu"
    },
    "last_chat_at": "2025-01-15T10:30:00.000Z"
}
```

**Response Fields (Heroine):**

| Field | Type | Description |
|-------|------|-------------|
| player_id | string | Player ID |
| npc_id | int | NPC ID |
| npc_type | string | NPC type (`"heroine"`) |
| conversation_buffer | array | Recent conversation history (up to 20 entries) |
| conversation_buffer[].role | string | Role (`"user"` or `"assistant"`) |
| conversation_buffer[].content | string | Dialogue content |
| short_term_summary | string | Short-term summary |
| summary_list | array | List of summaries |
| turn_count | int | Current conversation turn count |
| last_summary_at | string/null | Timestamp of the last generated summary |
| recent_used_keywords | array | Favorite keywords used within the last 5 turns |
| state | object | Heroine state |
| state.affection | int | Affection (0-100) |
| state.sanity | int | Sanity (0-100) |
| state.memoryProgress | int | Memory progress (0-100) |
| state.emotion | int | Current emotion (0-6) |
| state.player_known_name | string/null | Player name remembered by the NPC (`null` if unknown) |
| last_chat_at | string/null | Timestamp of the last chat (ISO 8601) |

#### Response (Grand Sage Session)

```json
{
    "player_id": 10001,
    "npc_id": 0,
    "npc_type": "sage",
    "conversation_buffer": [
        {"role": "user", "content": "What is this world?"},
        {"role": "assistant", "content": "Hmm, curious, are you..."}
    ],
    "short_term_summary": "",
    "summary_list": [],
    "turn_count": 3,
    "last_summary_at": null,
    "state": {
        "scenarioLevel": 3,
        "emotion": 0,
        "player_known_name": "Minsu"
    },
    "last_chat_at": "2025-01-15T10:30:00.000Z"
}
```

**Response Fields (Grand Sage):**

| Field | Type | Description |
|-------|------|-------------|
| player_id | string | Player ID |
| npc_id | int | NPC ID (`0` for Grand Sage) |
| npc_type | string | NPC type (`"sage"`) |
| conversation_buffer | array | Recent conversation history (up to 20 entries) |
| short_term_summary | string | Short-term summary |
| summary_list | array | List of summaries |
| turn_count | int | Current conversation turn count |
| last_summary_at | string/null | Timestamp of the last generated summary |
| state | object | Grand Sage state |
| state.scenarioLevel | int | Scenario level (1-10) |
| state.emotion | int | Current emotion (0-6) |
| state.player_known_name | string/null | Player name remembered by the NPC (`null` if unknown) |
| last_chat_at | string/null | Timestamp of the last chat (ISO 8601) |

---

### GET /api/npc/npc-conversation/active/{player_id}

Retrieves the currently active NPC-to-NPC conversation.

#### Request (Path Parameter)

**Request Fields:**

| Parameter | Type | Description |
|-----------|------|-------------|
| player_id | string | Player ID |

#### Response (Conversation Active)

```json
{
    "active": true,
    "conversation": {
        "active": true,
        "npc1_id": 1,
        "npc2_id": 2,
        "started_at": "2025-01-15T10:30:00.000Z"
    }
}
```

**Response Fields (Conversation Active):**

| Field | Type | Description |
|-------|------|-------------|
| active | bool | Whether a conversation is active (`true`) |
| conversation | object | Conversation information |
| conversation.active | bool | Whether the conversation is active |
| conversation.npc1_id | int | First NPC ID |
| conversation.npc2_id | int | Second NPC ID |
| conversation.started_at | string | Conversation start timestamp (ISO 8601) |

#### Response (No Conversation)

```json
{
    "active": false,
    "conversation": null
}
```

**Response Fields (No Conversation):**

| Field | Type | Description |
|-------|------|-------------|
| active | bool | Whether a conversation is active (`false`) |
| conversation | null | No conversation information |

---

## 9. Error Responses

### 404 Not Found

```json
{
    "detail": "Session not found"
}
```

### 500 Internal Server Error

```json
{
    "detail": "An internal server error occurred"
}
```

---

## 10. Protocol Summary Table

| Feature | Method | Endpoint | Request Body | Response |
|---------|--------|----------|--------------|----------|
| Login | POST | /api/npc/login | playerId, scenarioLevel, heroines[] | success, message |
| Heroine Chat | POST | /api/npc/heroine/chat/sync | playerId, heroineId, text | text, emotion(int), affection, sanity, memoryProgress |
| **Heroine Chat + Voice** | POST | /api/npc/heroine/chat/sync/voice | playerId, heroineId, text | text, emotion, emotion_intensity, audio_base64, ... |
| Grand Sage Chat | POST | /api/npc/sage/chat/sync | playerId, text | text, emotion(int), scenarioLevel, infoRevealed |
| **Grand Sage Chat + Voice** | POST | /api/npc/sage/chat/sync/voice | playerId, text | text, emotion, emotion_intensity, audio_base64, ... |
| Generate Heroine-to-Heroine Conversation | POST | /api/npc/heroine-conversation/generate | playerId, heroine1Id, heroine2Id, situation?, turnCount? | id, content, conversation[] |
| **Heroine-to-Heroine Conversation + Voice** | POST | /api/npc/heroine-conversation/generate/voice | playerId, heroine1Id, heroine2Id, situation?, turnCount? | conversation[] (each turn includes audio_base64) |
| Get Heroine-to-Heroine Conversations | GET | /api/npc/heroine-conversation | player_id, heroine1_id?, heroine2_id?, limit? | conversations[] |
| Interrupt Heroine-to-Heroine Conversation | POST | /api/npc/heroine-conversation/interrupt | playerId, conversationId, interruptedTurn, heroine1Id, heroine2Id | success, message, interrupted_turn |
| Enter Guild | POST | /api/npc/guild/enter | playerId | success, message |
| Leave Guild | POST | /api/npc/guild/leave | playerId | success, message, activeConversation |
| Get Guild Status | GET | /api/npc/guild/status/{player_id} | - | in_guild, active_conversation |
| Get Session | GET | /api/npc/session/{player_id}/{npc_id} | - | Session info (state, conversation buffer, etc.) |
| Get Active NPC Conversation | GET | /api/npc/npc-conversation/active/{player_id} | - | active, conversation |
