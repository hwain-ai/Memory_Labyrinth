---
created_at:
- 2026-01-03 04:50
updated_at:
- 2026-01-03-Saturday 04:50
tags:
aliases:
type:
- Research / Reference
Area/Resource:
Project:
---

## NPC System Core Technologies Summary

> **Language:** [한국어](../NPC_%ED%95%B5%EC%8B%AC%EA%B8%B0%EC%88%A0%20%EC%A0%95%EB%A6%AC.md) | English

---

## 1. Long-Term Memory System (Replacing Mem0)

### Rationale
| Limitations of Mem0 | Need for In-House Implementation |
|------------|-----------------|
| Lack of metadata makes speaker/subject distinction impossible | Hallucinations occur where NPCs mistake user information for their own |
| Uses vector similarity only | Cannot account for recency, importance, or keyword matching |
| Stores full conversations | Accumulation of unnecessary data degrades retrieval efficiency |

### Implementation
- **Fact-Level Storage**: For efficient RAG retrieval as data accumulates over time, instead of storing full conversations, extracts core facts via LLM and stores them in **Subject + Predicate + Object (SPO) format**
- **Structured Metadata**: Explicitly stores `speaker`, `subject`, `content_type` (preference/event/evaluation), and `importance` (1–10)
- **Deduplication**: Handles duplicate memories using `valid_at` and `invalid_at`

### Key Features
- Selectively extracts only facts worth storing from conversations
- Clearly distinguishes speaker and subject to prevent confusion
- Invalidates existing memories when preferences change (soft delete)

---

## 2. Hybrid Search (4-Factor Scoring)

### Rationale
| Limitations of Single-Method Search | Advantages of Hybrid Search |
|-----------------|------------------|
| Vector only: Searching for "cat" also scores "dog" highly | Keyword matching complements precision |
| Keyword only: Cannot retrieve synonyms or similar expressions | Vector search captures semantic similarity |
| Older memories receive the same score | Recency weighting prioritizes fresher memories |

### Implementation
- **pgvector**: Cosine-similarity-based vector search using an HNSW index
- **PGroonga**: Keyword search using Korean morphological analysis + the BM25 algorithm
- **Weighted Sum**: Combines 4 factors with weights to compute the final score
  - Recency 0.15 + Importance 0.15 + Relevance 0.50 + Keyword 0.20

### Key Features
- Considers both semantic similarity and keyword accuracy simultaneously
- Grants bonus weight to recent and important memories
- Directly controls complex scoring queries via Raw SQL (no ORM)

---

## 3. Hypernym (Parent) Keyword Expansion

### Rationale
| Problem | Need for Solution |
|------|------------|
| After storing "I like apples", searching for "fruit" fails to find it | Need to expand search scope using parent (hypernym) concepts |

### Implementation
- **LLM Keyword Extraction**: Extracts specific keywords together with parent categories during Fact extraction
  - Example: "grape" → keywords: `["grape", "fruit", "food", "preference"]`
- **Combined Embedding**: Concatenates into `"content (Keywords: keyword1, keyword2...)"` before generating embeddings
- **PGroonga Index**: Indexes `content` + `keywords` array together for search

### Key Features
- Enables retrieval using both specific terms and parent concepts
- Searches the keyword array via PGroonga to match diverse expressions

---

## 4. Duplicate / Conflict Detection

### Rationale
| Problem | Need for Solution |
|------|------------|
| Repeated storage of identical content | Accumulation of unnecessary data |
| Preference changes not reflected | Confusion if both "likes apples" → "dislikes apples" remain valid |

### Implementation
- **2-Stage Duplicate Check**:
  - 90% similarity or higher: Judged as an exact duplicate and immediately invalidated
  - 55–90% similarity + same `content_type`: Prompts LLM to determine whether a conflict exists
- **Preference Change Tracking**: Sets `invalid_at` on the existing memory when a conflict is determined

### Key Features
- 1st-stage filtering via embedding similarity (fast processing)
- 2nd-stage judgment via LLM (accurate conflict detection)
- Invalidates outdated preferences so only the latest preference remains valid

---

## 5. Short-Term Memory Summarization

### Rationale
| Problems with Conventional Summarization | Need for Solution |
|----------------|------------|
| Summarizing every conversation → accumulation of junk data | Maintain quality via selective summarization |
| Clearing all at once creates a state with no summary | Maintain continuity via gradual pruning |

### Implementation
- **Conditional Summary Generation**:
  - 10 or more turns: Generate the first summary
  - 20 or more turns OR 3 hours elapsed: Generate an additional summary
- **List Management**: Maintains up to 5 entries in a chronological list
- **Importance-Based Deletion**: When exceeding 5 entries, deletes lowest-importance items first; however, the highest-importance item has its importance decremented by 1 and is preserved

### Key Features
- Maintains conversation freshness
- Retains important context longer
- Prevents context window waste

---

## 6. Improving Scenario Retrieval Accuracy

### Rationale
| Problem | Cause |
|------|------|
| Returns irrelevant scenarios even when classified as `scenario_inquiry` | Low vector similarity between user questions and scenario data |

### Implementation
- **Metadata Expansion**: Adds searchable keywords/synonyms to scenario data
  - Example: Added `title`, `keywords`, and `synonyms` columns
- **Hybrid Search Application**: Applies `pgvector` + `PGroonga` search to the scenario table as well
- **`memory_progress`-Based Filter**: Searches only within the unlocked progress range

### Key Features
- Accurately matches scenarios even for variously phrased questions
- Excludes locked scenarios from search targets

---

## 7. Follow-Up Question Handling

### Rationale
| Problem | Cause |
|------|------|
| "Why did you go to the forest back then?" → classified as `general` | Intent classification only referenced summaries, lacking concrete context |
| `newly_unlocked_scenario` is only valid for the current turn | Unable to track newly unlocked memories in subsequent turns |

### Implementation
- **Direct Injection of Recent 3 Turns**: Includes the actual last 3 turns of dialogue instead of summaries in the intent classification prompt
- **Maintaining `recently_unlocked_memory` State**: Retains unlocked memory information for 5 turns with a TTL
- **Enhanced Demonstrative Recognition**: Classifies as `scenario_inquiry` when demonstratives such as "back then", "that", or "what you just said" refer to recently unlocked memories

### Key Features
- Classifies utterances as scenario inquiries when demonstratives refer to memories/past events from recent NPC dialogue
- Accurately handles related follow-up questions for up to 5 turns immediately after unlocking

---

## 8. Response Time Optimization

### Rationale
| Problem | Goal |
|------|------|
| Response latency in the 5–8 second range | Reduce to the 2–3 second range |

### Implementation
- **Search Pipeline Optimization**: Performs only necessary searches based on intent classification results
- **Asynchronous Background Persistence**: Handles DB persistence (long-term memory, checkpoints) in background tasks after returning the response
- **Prompt Token Optimization**: Caps intent classification at `max_tokens=20` and response generation at `max_tokens=200`
- **Dynamic Prompting**: Selectively injects only necessary context into the prompt

### Key Features
- Minimizes LLM call count (1 intent classification + 1 response generation)
- Reduces latency by skipping unnecessary searches
- Returns the response first and handles persistence in post-processing

---

## 9. Specifying Failure Conditions in Prompts

### Rationale
| Problem | Cause |
|------|------|
| NPC verbatim-copies previous conversation content | Fails to recognize whether a memory is newly unlocked |

### Implementation
- **Explicit Failure Conditions**: Adds a "What you must NEVER do" section to the prompt
  - Example: "Do not repeat verbatim what you said previously"
  - Example: "Do not talk about memories that have not been unlocked"
- **Explicit Unlock State**: Includes current `memoryProgress` and accessible scenario range in the prompt

### Key Features
- Enables the LLM to recognize unlock status and respond appropriately
- Prevents repetitive or inappropriate responses

---

## 10. NPC-NPC Conversation Interruption

### Rationale
| Requirement | Need |
|---------|--------|
| When the user interrupts an NPC-to-NPC conversation | Treat all conversation after the interruption point as "never happened" |

### Implementation
- **Recording `interruptedTurn`**: Saves the turn number at the point of user intervention
- **3-Stage Invalidation**:
  1. Truncate checkpoint: Delete turns after that turn from `npc_npc_checkpoints`
  2. Invalidate long-term memories: Set `invalid_at` on turns after that turn in `npc_npc_memories`
  3. Truncate Redis session: Delete turns after that turn from the conversation buffer

### Key Features
- When asked "What were you just talking about with them?", summarizes only up to the interruption point
- Future conversation content is not retained in memory

---

## Summary Table

| Technology / Feature | Rationale | Implementation | Key Features |
| ---------------- | ---------------- | ---------------------------- | ------------------ |
| **Long-Term Memory** | Mem0 metadata/search limitations | Fact-level storage + structured metadata | Speaker/subject distinction, preference change tracking |
| **Hybrid Search** | Limitations of vector/keyword alone | pgvector + PGroonga 4-factor scoring | Achieves both precision and flexibility |
| **Hypernym Keywords** | Inability to search specific → abstract | LLM extracts parent categories together | Searchable with diverse expressions |
| **Duplicate Detection** | Data accumulation / preference conflicts | 2-stage similarity check + LLM judgment | Keeps only the latest information valid |
| **Short-Term Memory Summarization** | Accumulation of junk data | Conditional generation + importance-based deletion | Preserves freshness and key context |
| **Scenario Retrieval** | Low question-scenario similarity | Metadata expansion + hybrid search | Accurate matching across diverse questions |
| **Follow-Up Handling** | Unable to grasp demonstrative context | Inject recent 3 turns + retain unlocked memory for 5 turns | Supports continuous conversation flow |
| **Response Optimization** | 3-second range response time | Async storage + token capping + dynamic prompt | Reduced to 2–3 second range |
| **Failure Conditions** | Failure to recognize memory unlocks | Specify prohibited behaviors in prompts | Prevents inappropriate responses |
| **NPC-NPC Interruption** | Handling user intervention | 3-stage invalidation (DB + memory + session) | Maintains consistency up to interruption point |
