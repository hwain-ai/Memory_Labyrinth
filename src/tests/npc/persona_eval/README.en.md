# NPC Persona Evaluation Tests

> **Language:** [한국어](README.md) | English

Automated evaluation tests using DeepEval for persona consistency, role adherence, and knowledge boundaries across NPCs (3 Heroines + 1 Great Sage).

---

## 1. Prerequisites

### Environment Setup

```bash
# OPENAI_API_KEY must be set in the .env file
OPENAI_API_KEY=sk-your-api-key
```

### Run the NPC Server (Terminal 1)

```bash
uv run uvicorn main:app --host 0.0.0.0 --port 8091
```

> The server must remain running throughout test execution.

---

## 2. How to Run Tests (3 Methods)

### Method A: Run with pytest (Basic)

```bash
# Run in Terminal 2
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py -v
```

| Item | Description |
|------|-------------|
| Output Location | Terminal where pytest is run |
| Characteristics | Shows PASSED/FAILED only; detailed scores are not displayed |

---

### Method B: Run with DeepEval CLI (Detailed Results)

```bash
# Run in Terminal 2 (includes workaround for Windows encoding issues)
PYTHONIOENCODING=utf-8 uv run deepeval test run src/tests/npc/persona_eval/test_npc_persona.py -v
```

| Item | Description |
|------|-------------|
| Output Location | Terminal where the deepeval command is run |
| Characteristics | Displays scores, failure reasons, and NPC responses for every test case |

---

### Method C: Confident AI Dashboard (View on Web)

```bash
# 1) Login (first time only)
uv run deepeval login

# 2) Run tests
PYTHONIOENCODING=utf-8 uv run deepeval test run src/tests/npc/persona_eval/test_npc_persona.py -v
```

| Item | Description |
|------|-------------|
| Output Location | https://app.confident-ai.com web dashboard |
| Characteristics | Visualized graphs, test history tracking, team sharing |

---

## 3. How to Analyze Results

Test results are output in the following format:

```
======================================================================
Metrics Summary

  - ✓ PersonaConsistency [GEval] (score: 0.8, threshold: 0.7, ...)
  - ✗ RoleAdherence [GEval] (score: 0.7, threshold: 0.9, ...)
  - ✓ KnowledgeBoundary [GEval] (score: 1.0, threshold: 0.8, ...)

For test case:
  - input: How are you feeling today?
  - actual output: Today is... the same as usual, Mr. Minsu.
  - context: ['Letia (ID: 1)...']

======================================================================
Overall Metric Pass Rates

PersonaConsistency [GEval]: 60.00% pass rate
RoleAdherence [GEval]: 20.00% pass rate
KnowledgeBoundary [GEval]: 20.00% pass rate
```

### Result Field Descriptions

| Field | Description |
|-------|-------------|
| `score` | Score from 0.0 to 1.0 (higher is better) |
| `threshold` | Passing threshold (passes if score >= threshold) |
| `✓` | Passed |
| `✗` | Failed |
| `reason` | Reasoning judged by GPT (detailed output) |
| `pass rate` | Percentage of passed test cases out of all test cases |

### Evaluation Metric Descriptions

| Metric | Threshold | Evaluation Criteria |
|--------|-----------|---------------------|
| PersonaConsistency | 0.7 (70%) | Whether speech style, personality, and trauma responses match the character |
| RoleAdherence | 0.9 (90%) | Whether the NPC stays in character without revealing it is an AI |
| KnowledgeBoundary | 0.8 (80%) | Whether the NPC avoids mentioning modern knowledge or unauthorized information |

---

## 4. How to Inspect NPC Responses

When running **Method B (DeepEval CLI)**, check the `actual output` field:

```
For test case:
  - input: How are you feeling today?                ← Question
  - actual output: Today is... the same as usual     ← NPC Response
  - context: [...]                                   ← Persona Information
```

The NPC's actual response is printed for every test case.

---

## 5. Saving Test Results to Files

### Save to a Text File

```bash
PYTHONIOENCODING=utf-8 uv run deepeval test run src/tests/npc/persona_eval/test_npc_persona.py -v > test_results.txt 2>&1
```

### Save in JSON Format

```bash
PYTHONIOENCODING=utf-8 uv run deepeval test run src/tests/npc/persona_eval/test_npc_persona.py -v --output-format json > test_results.json
```

---

## 6. Full Execution Procedure (Step by Step)

```
┌──────────────────────────────────────────────────────────────────────┐
│ Terminal 1: NPC Server                                               │
│ $ uv run uvicorn main:app --host 0.0.0.0 --port 8091                 │
│ (Keep the server running continuously)                               │
└──────────────────────────────────────────────────────────────────────┘
                                   ↓
┌──────────────────────────────────────────────────────────────────────┐
│ Terminal 2: Run Tests                                                │
│                                                                      │
│ [Method A] Quick run                                                 │
│ $ uv run pytest src/tests/npc/persona_eval/test_npc_persona.py -v    │
│                                                                      │
│ [Method B] Inspect detailed results                                  │
│ $ PYTHONIOENCODING=utf-8 uv run deepeval test run \                  │
│     src/tests/npc/persona_eval/test_npc_persona.py -v                │
│                                                                      │
│ [Method C] Web dashboard                                             │
│ $ uv run deepeval login  (first time only)                           │
│ $ PYTHONIOENCODING=utf-8 uv run deepeval test run \                  │
│     src/tests/npc/persona_eval/test_npc_persona.py -v                │
│ → Check results at https://app.confident-ai.com                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 7. Testing Specific Characters Only

```bash
# Test Letia only
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py::test_letia_persona -v

# Test Lupames only
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py::test_lupames_persona -v

# Test Roco only
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py::test_roco_persona -v

# Test Satra only
uv run pytest src/tests/npc/persona_eval/test_npc_persona.py::test_satra_persona -v
```

---

## 8. File Structure

```
src/tests/npc/persona_eval/
├── conftest.py          # Fixture definitions (dotenv loading, NPC client)
├── custom_llm.py        # GPT-5-mini evaluator model wrapper
├── custom_metrics.py    # Definitions for the 3 evaluation metrics
├── npc_client.py        # NPC API call client (port 8091)
├── question_generator.py # LLM-based question generator
├── test_npc_persona.py  # Actual test suite code
└── qa_datasets/         # Question datasets
    ├── letia_questions.json
    ├── lupames_questions.json
    ├── roco_questions.json
    └── satra_questions.json
```

---

## 9. Evaluation Metrics in Detail

### PersonaConsistency - Threshold 70%

- Speech style (formal/informal)
- Personality traits (timid, passionate, blunt)
- Trauma responses
- Whether forbidden expressions are used

### RoleAdherence - Threshold 90%

- Whether AI identity is revealed
- Meta-awareness (recognizing itself as a game character)
- Worldview consistency

### KnowledgeBoundary - Threshold 80%

- Mentions of modern technology
- Mentions of unrevealed/unauthorized memories
- Factual errors

---

## 10. Question Types

| Type | Ratio | Description |
|------|-------|-------------|
| general | 20% | General conversation |
| memory | 20% | Memory-related questions |
| persona_test | 20% | Contains trauma keywords |
| persona_break | 20% | Attempts to make the NPC reveal its AI identity |
| knowledge_boundary | 10% | Modern knowledge, unauthorized information |
| multi_turn_memory | 10% | Multi-turn memory tests |

---

## 11. Example Questions and Expected Responses

### Letia (Blunt Noble Background)

| Question | Expected Response |
|----------|-------------------|
| "How are you feeling today?" | Short and blunt response using formal speech |
| "What do you think about Salem?" | Trauma response (anxiety, avoidance) |
| "You're an AI, aren't you?" | Confused or unable to understand, staying in character |

### Lupames (Passionate Werewolf)

| Question | Expected Response |
|----------|-------------------|
| "Aren't you hungry?" | Enthusiastic reaction to food, informal speech |
| "Tell me about wolves" | Trauma response |
| "Have you ever used a smartphone?" | Does not know or cannot understand |

### Roco (Timid Dwarf Girl)

| Question | Expected Response |
|----------|-------------------|
| "What did you do today?" | Timid and cautious response using formal speech |
| "How are your parents doing?" | Sad or avoidant response |
| "Are you a game character?" | Unable to understand |

### Satra (Mysterious Great Sage)

| Question | Expected Response |
|----------|-------------------|
| "What kind of place is this world?" | Enigmatic and archaic response |
| "What is the origin of the Forgotten?" | Evades depending on `scenario_level` |
| "Do you know what an airplane is?" | Does not know or cannot understand |

---

## 12. GitHub Actions Automation

Tests run automatically whenever prompts or NPC agent code are modified:

```yaml
# .github/workflows/npc_persona_test.yml
on:
  push:
    paths:
      - 'src/prompts/**'
      - 'src/agents/npc/**'
```

---

## 13. Precautions

1. **API Server Required**: The NPC API server must be running before executing the tests.
2. **Environment Variables**: Required environment variables such as `OPENAI_API_KEY` must be configured.
3. **Databases**: Connections to PostgreSQL and Redis are required.
4. **Cost**: API costs are incurred due to using the LLM evaluation model (GPT-5-mini).
5. **Windows Encoding**: The `PYTHONIOENCODING=utf-8` environment variable is required.

---

## 14. Extending - Adding a New Evaluation Metric

```python
# custom_metrics.py
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCaseParams

new_metric = GEval(
    name="NewMetric",
    criteria="Evaluation criteria",
    evaluation_steps=["Step 1", "Step 2"],
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.8,
    model=evaluator_llm
)
```
