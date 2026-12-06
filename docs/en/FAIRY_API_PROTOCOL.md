# Fairy API Documentation

> **Language:** [한국어](../../FAIRY_API_PROTOCOL.md) | English

API specification for the Fairy agent. Handles in-dungeon interactions and dialogue, as well as guild dialogue.

- **Base URL**: `/api/fairy`

## 1. Dungeon

**Usage Note**
> The `/api/fairy/dungeon/talk` and `/api/fairy/dungeon/interaction` APIs **must be called together**.  
> For a single user input, the dialogue response (Talk) and the in-game action (Interaction) must each be processed in parallel, and the results applied to the client.

### 1-1. Fairy - Dungeon Dialogue (Talk)

Handles dialogue between the player and the Fairy during dungeon exploration.

- **Endpoint**: `POST /dungeon/talk`
- **Description**: 
  - Returns the Fairy's text response to the user's question.
  - **Performance Notes**:
    - **Past recollection/memory-related questions**: Response generation may take a long time (Latency High).
    - **General/current situation questions**: Response speed is very fast (Latency Low).

### Request Format (Body)


| Field                           | Type            | Required | Description                                                          |
| :------------------------------ | :-------------- | :------- | :------------------------------------------------------------------- |
| `dungeonPlayer`                 | Object          | Yes      | **Real-time state data** of the dungeon player                       |
| ├── `playerId`                  | String          | Yes      | Unique player ID                                                     |
| ├── `heroineId`                 | Integer         | Yes      | Unique heroine ID                                                    |
| ├── `currRoomId`                | Integer         | Yes      | ID of the currently occupied room                                    |
| ├── `difficulty`                | Integer         | Yes      | Dungeon difficulty (default: 0)                                      |
| ├── `stats`                     | Object          | Yes      | Player's combat, movement, and skill **stat data**                   |
| │   ├── `hp`                    | Integer         | Yes      | Current HP (default: 250)                                            |
| │   ├── `moveSpeed`             | Float           | Yes      | Movement speed multiplier (default: 1.0)                             |
| │   ├── `attackSpeed`           | Float           | Yes      | Attack speed multiplier (default: 1.0)                               |
| │   ├── `cooldownReduction`     | Float           | Yes      | Cooldown reduction multiplier                                        |
| │   ├── `strength`              | Integer         | Yes      | Strength                                                             |
| │   ├── `dexterity`             | Integer         | Yes      | Dexterity                                                            |
| │   ├── `intelligence`          | Integer \| null | No       | Intelligence (default: Null)                                         |
| │   ├── `critChance`            | Float           | No       | Critical hit chance 20 ~ 100                                         |
| │   ├── `skillDamageMultiplier` | No              | Yes      | Skill damage increase (multiplicative) 1 ~ 5                         |
| │   └── `autoAttackMultiplier`  | No              | Yes      | Basic attack damage increase (multiplicative) 1 ~ 5                  |
| ├── `weaponId`                  | Integer         | No       | Currently equipped weapon ID                                         |
| ├── `skillIds`                  | List[int]       | No       | List of skill IDs owned by the player                                |
| └── `inventory`                 | List[int]       | No       | List of item IDs in the inventory                                    |
| `question`                      | String          | Yes      | User's question (e.g., `"Please turn on the light in the current room"`) |
| `targetMonsterIds`              | List[int]       | No       | List of targeted monster IDs (default: `[]`)                         |
| `nextRoomIds`                   | List[int]       | No       | List of room IDs the heroine can move to (default: `[]`)             |


```json
{
    "dungeonPlayer": {
        "playerId": "TEST0",
        "heroineId": 1,
        "currRoomId": 3,
        "difficulty": 0,
        "stats":{
            "hp": 250,
            "moveSpeed": 1.0,
            "attackSpeed": 1.0,
            "cooldownReduction" : 1,
            "strength": 8,
            "dexterity": 1,
            "intelligence": null,
            "critChance": 20.0,
            "skillDamageMultiplier" : 1.0,
            "autoAttackMultiplier": 1.0
        },
        "skillIds":[0,1],
        "weaponId": 21,
        "inventory": [
            0,
            22,
            42
        ]
    },
    "question": "What should I do now?",
    "targetMonsterIds": [],
    "nextRoomIds": [0,1]
}
```

### Response Format (Body)
| Field | Type | Description |
| :--- | :--- | :--- |
| `response_text` | String | Fairy's response text |
```json
{
  "response_text": "I'll turn on the light in the current dungeon. The room is bright now!"
}
```

### 1-2. Fairy - Dungeon Interaction (Interaction)

Determines in-game system actions (turning on lights, using items, etc.) based on what the user says during dungeon exploration.

- **Endpoint**: `POST /dungeon/interaction`
- **Description**: Returns the in-game actions the Fairy should perform. Must be called together with the dialogue API to synchronize actions.

#### Request Format (Body)

| Field                           | Type            | Required | Description                                        |
| :------------------------------ | :-------------- | :------- | :------------------------------------------------- |
| `question`                      | String          | Yes      | User's question                                    |
| `dungeonPlayer`                 | Object          | Yes      | **Real-time state data** of the dungeon player     |
| ├── `playerId`                  | String          | Yes      | Unique player ID                                   |
| ├── `heroineId`                 | Integer         | Yes      | Unique heroine ID                                  |
| ├── `currRoomId`                | Integer         | Yes      | ID of the currently occupied room                  |
| ├── `difficulty`                | Integer         | Yes      | Dungeon difficulty (default: 0)                    |
| ├── `stats`                     | Object          | Yes      | Player's combat, movement, and skill **stat data** |
| │   ├── `hp`                    | Integer         | Yes      | Current HP (default: 250)                          |
| │   ├── `moveSpeed`             | Float           | Yes      | Movement speed multiplier (default: 1.0)           |
| │   ├── `attackSpeed`           | Float           | Yes      | Attack speed multiplier (default: 1.0)             |
| │   ├── `cooldownReduction`     | Float           | Yes      | Cooldown reduction multiplier                      |
| │   ├── `strength`              | Integer         | Yes      | Strength                                           |
| │   ├── `dexterity`             | Integer         | Yes      | Dexterity                                          |
| │   ├── `intelligence`          | Integer \| null | No       | Intelligence (default: Null)                       |
| │   ├── `critChance`            | Float           | No       | Critical hit chance 20 ~ 100                       |
| │   ├── `skillDamageMultiplier` | No              | Yes      | Skill damage increase (multiplicative) 1 ~ 5       |
| │   └── `autoAttackMultiplier`  | No              | Yes      | Basic attack damage increase (multiplicative) 1 ~ 5 |
| ├── `weaponId`                  | Integer         | No       | Currently equipped weapon ID                       |
| ├── `skillIds`                  | List[int]       | No       | List of skill IDs owned by the player              |
| └── `inventory`                 | List[int]       | No       | List of item IDs in the inventory                  |


```json
{
  "question": "Use the best one",
  "dungeonPlayer": {
        "playerId": "76561198301668617",
        "heroineId": 1,
        "currRoomId": 1,
        "difficulty": 0,
        "stats":{
            "hp": 250,
            "moveSpeed": 1.0,
            "attackSpeed": 1.0,
            "cooldownReduction" : 1,
            "strength": 8,
            "dexterity": 1,
            "intelligence": null,
            "critChance": 20.0,
            "skillDamageMultiplier" : 1.0,
            "autoAttackMultiplier": 1.0
        },
        "skillIds":[0,1],
        "weaponId": 21,
        "inventory": [
            0,
            22,
            42
        ]
  }
}
```

#### Response Format (Body)

| Field | Type | Description |
| :--- | :--- | :--- |
| `roomLight` | Integer | Whether to adjust room brightness (`0`: no action, `1`: turn on, `2`: turn off) |
| `isCheckNextRoom` | Boolean | Whether checking the next room is needed (`false` if no Fairy action is required) |
| `useItemId` | Integer (Optional) | ID of the item to use (`null`: do not use) |

```json
{
  "roomLight": true,
  "isCheckNextRoom": false,
  "useItemId": null
}
```

## 2. Guild

### Fairy - Guild Dialogue

Handles everyday dialogue with a heroine in the guild (lobby/base).

- **Endpoint**: `POST /guild/talk`
- **Description**: Generates dialogue reflecting the heroine's affection, sanity, and memory unlock state.

#### Request Format (Body)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `playerId` | Integer | Yes | User ID |
| `heroine_id` | Integer | Yes | Target heroine ID for the dialogue |
| `memory_progress` | Integer | Yes | Heroine memory unlock progress |
| `affection` | Integer | Yes | Heroine affection value |
| `sanity` | Integer | Yes | Heroine sanity value |
| `question` | String | Yes | User's question |
```json
{
  "playerId": 1001,
  "heroine_id": 1,
  "memory_progress": 50,
  "affection": 85,
  "sanity": 90,
  "question": "How are you feeling today?"
}
```
#### Response Format (Body)

| Field | Type | Description |
| :--- | :--- | :--- |
| `response_text` | String | Heroine's response text |

**Example JSON:**
```json
{
  "response_text": "I'm feeling great thanks to you! Let's do our best on today's mission too."
}
```
