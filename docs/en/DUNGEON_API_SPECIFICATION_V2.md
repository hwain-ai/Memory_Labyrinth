# Dungeon API Specification V2 (Unreal Engine Integration)

> **Language:** [한국어](../../DUNGEON_API_SPECIFICATION_V2.md) | English

## Base URL
`http://<server_ip>:8090/api/dungeon`

---
## 1. Dungeon Entrance (Floor 1 Creation)
**Endpoint:** `POST /api/dungeon/entrance`
**Description:** Called when players enter the dungeon (Floor 1). Initializes the dungeon session, cleans up previous unfinished sessions of the participating players, and generates Floor 1 and Floor 2 events based on the provided map structure.

### Request Body (`application/json`)

| Field         | Type  | Required | Description                                                      |
| :------------ | :---- | :------- | :--------------------------------------------------------------- |
| `playerIds`   | Array | Yes      | List of participating player IDs                                 |
| `heroineIds`  | Array | Yes      | List of participating heroine IDs                                |
| `heroineData` | Array | No       | Per-heroine state information (list, 1 object per heroine)       |
| `rawMaps`     | Array | Yes      | Map structure data for each floor (contains room info only)      |
| `usedEvents`  | Array | No       | List of previously used event IDs (to prevent duplicates)        |

```json
{
  "playerIds": ["TEST0", "TEST1"],
  "heroineIds": [1, 1],
  "heroineData": [10, 50],
  "rawMaps": [
    {
      "floor": 1,
      "rooms": [ ... ],
      "rewards": [ ... ]
    },
    {
      "floor": 2,
      "rooms": [ ... ],
      "rewards": [ ... ]
    }
  ],
  "usedEvents": []
}
```
- floor: Unique number for each floor (1, 2, ...). Must be included in each rawMaps entry.
- heroineData: Supports multiple heroines. Passed as a list with 1 object per heroine.
- playerIds, heroineIds: Passed once at the top level and automatically applied to each floor.
- Inside rawMaps, only room information (rooms, rewards, etc.) is included; playerIds/heroineIds are not included.


### Response Body (`application/json`)

| Field                   | Type    | Description                           |
| :---------------------- | :------ | :------------------------------------ |
| `success`               | Boolean | Whether the request succeeded         |
| `message`               | String  | Result message                        |
| `firstPlayerId`         | Integer | Host player ID (session key)          |
| `playerIds`             | Array   | List of participating player IDs      |
| `heroineIds`            | Array   | List of participating heroine IDs     |
| `heroineMemoryProgress` | Array   | `memoryProgress` value per heroine    |
| `events`                | Array   | List of generated events              |

```json
{
  "success": true,
  "message": "Dungeon entrance succeeded",
  "firstPlayerId": 1,
  "playerIds": [101, 102],
  "heroineIds": [1, 2],
  "heroineMemoryProgress": [50, 30],
  "events": [
    {
      "roomId": 1,
      "eventType": 4,
      "eventTitle": "Mad Merchant",
      "eventCode": "MAD_MERCHANT",
      "scenarioText": "Scene description text...",
      "scenarioNarrative": "Narrative text for UI display..."
    }
  ]
}
```

---

## 2. Dungeon Balancing (Boss Room / Next Floor Preparation)
**Endpoint:** `POST /balance`
**Description:** Called when players enter the boss room of the current floor. Performs balancing (monsters, difficulty) for the **next floor** and generates events for the next floor.

### Request Body (`application/json`)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `firstPlayerId` | String | Yes | Host player ID |
| `playerDataList` | Array | Yes | Current state information of each player (each entry includes heroineData) |
| `usedEvents` | Array | No | (Optional) List of previously used event IDs |

```json
{
  "firstPlayerId": "TEST0",
  "playerDataList": [
    {
      "heroineData": {
        "playerId": 101,
        "heroineId": 1,
        "memoryProgress": 50,
        "scenarioLevel": 3,
        "heroineStat": { ... }
      }
    },
    {
      "heroineData": {
        "playerId": 102,
        "heroineId": 2,
        "memoryProgress": 30,
        "scenarioLevel": 2,
        "heroineStat": { ... }
      }
    }
  ],
  "usedEvents": []
}
```

### Response Body (`application/json`)

| Field               | Type    | Description                                         |
| :------------------ | :------ | :-------------------------------------------------- |
| `success`           | Boolean | Whether the request succeeded                       |
| `message`           | String  | Result message                                      |
| `firstPlayerId`     | Integer | Host player ID                                      |
| `monsterPlacements` | Array   | List of monster info to be placed on the next floor |

```json
{
  "success": true,
  "message": "Dungeon balancing succeeded",
  "firstPlayerId": 1,
  "monsterPlacements": [
    { "roomId": 4, "monsterId": 101, "count": 1 }
  ]
}
```

---

## 3. Floor Clear (State Update)
**Endpoint:** `PUT /clear`
**Description:** Called when players clear the current floor (defeat the boss). Marks the current floor as "finishing (`is_finishing = true`)" so that the client can request map generation for the next floor.

### Request Body (`application/json`)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `playerIds` | Array | Yes | List of player IDs who cleared the floor |

```json
{
  "playerIds": ["TEST0"] // Host only      // List of player IDs who cleared the floor
}
```

### Response Body (`application/json`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `success` | Boolean | Whether the request succeeded |
| `message` | String | Result message |
| `finishedFloor` | Integer | Completed floor number |

```json
{
  "success": true,
  "message": "Floor 1 completed",
  "finishedFloor": 1
}
```
*Note: If **even one** of the provided `playerIds` is in an active dungeon, that session will be identified.*

---

## 4. Event Selection
**Endpoint:** `POST /event/select`
**Description:** Called when a player selects an option in an event room. Analyzes the user's input (text) to apply the reward/penalty of the closest matching option, or detects unexpected actions.

### Request Body (`application/json`)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `firstPlayerId` | Integer | Yes | Host player ID |
| `selectingPlayerId` | Integer | Yes | ID of the player who made the selection |
| `roomId` | Integer | Yes | ID of the room where the event occurred |
| `choice` | String | Yes | Text of the selected choice (free-form input supported) |

```json
{
  "firstPlayerId":"TEST0",       // Host player ID
  "selectingPlayerId":"TEST0",   // ID of the player who made the selection
  "roomId": 1,              // ID of the room where the event occurred
  "choice": "Attack the merchant" // Text of the selected choice (free-form input supported)
}
```

### Response Body (`application/json`)

| Field | Type | Description |
| :--- | :--- | :--- |
| `success` | Boolean | Whether the request succeeded |
| `firstPlayerId` | String | Host player ID |
| `selectingPlayerId` | String | ID of the player who made the selection |
| `roomId` | Integer | ID of the room where the event occurred |
| `outcome` | String | Outcome narrative generated by the LLM |
| `rewardId` | Object / Array / null | Acquired reward information — may be returned not only as a string ID, but also as a struct (dict) or list. (e.g., `{ "weaponId": 20 }` or `[ {"monsterId": 3, "count":1} ]`) |
| `penaltyId` | Object / Array / null | Applied penalty information — may be returned not only as a string ID, but also as a struct (dict) or list. |


```json
{
"success": true,
"firstPlayerId": "TEST0",
"selectingPlayerId": "TEST0",
"roomId": 2,
"outcome": "...", // Event selection outcome
"rewardId": {"weaponId": 2}, // Set to ID based on the data spreadsheet
"penaltyId": [
        {
            "stat": {
                "name": "hp",
                "value": -10,
                "duration": 0
            }
        },
        {
            "monsterId": [
                0
            ]
        }
    ]
}
```


---
## 5. Next Floor Entrance
**Endpoint:** `POST /nextfloor`
**Description:** Called when players enter the next floor. For example, when entering Floor 2 after clearing Floor 1, it receives Floor 3's `raw_map` data, performs balancing, and returns Floor 3's events.

### Request Body (`application/json`)

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `rawMap` | Object | Yes | Map structure data generated by Unreal Engine |
| `heroineData` | Object | Yes | Per-heroine state information (list, 1 object per heroine) |
| `usedEvents` | Array | No | (Optional) List of previously used event IDs |

```json
{
  "rawMap": {
    "floor": 3, // Here, floor must be included.
    "playerIds": ["TEST0", "TEST1"],
    "heroineIds": [1, 2],
    "rooms": [ ... ],
    "rewards": [ ... ]
  },
  "heroineData": [10, 50],
  "usedEvents": []
}
```

### Response Body (`application/json`)

| Field                   | Type    | Description                        |
| :---------------------- | :------ | :--------------------------------- |
| `success`               | Boolean | Whether the request succeeded      |
| `message`               | String  | Result message                     |
| `floorId`               | Integer | ID of the floor to be generated    |
| `playerIds`             | Array   | List of participating player IDs   |
| `heroineIds`            | Array   | List of participating heroine IDs  |
| `heroineMemoryProgress` | Array   | `memoryProgress` value per heroine |
| `events`                | Array   | List of generated events           |

```json
{
  "success": true,
  "message": "Next floor entrance and event generation succeeded",
  "floorId": 3,
  "playerIds": ["TEST0", "TEST1"],
  "heroineIds": [1, 2],
  "heroineMemoryProgress": [50, 30],
  "events": [
    {
      "roomId": 5,
      "eventType": 2,
      "eventTitle": "Suspicious Room",
      "eventCode": "SUSPICIOUS_ROOM",
      "scenarioText": "The room is dark and quiet...",
      "scenarioNarrative": "Narrative text for UI display...",
    }
  ]
}
```
---

## Data Types and Enums

### Room Types (Integer)
| Value | Type | Description |
| :--- | :--- | :--- |
| 0 | Empty | No monsters, no events |
| 1 | Monster | Normal combat room |
| 2 | Event | Narrative event room |
| 3 | Treasure | Reward room |
| 4 | Boss | Boss combat room |

### Event Types
- **0**: No event
- **>0**: Specific event ID (internally mapped to an event scenario)

### Notes
- **Session Management**: `firstPlayerId` (Host) serves as the primary key identifying a dungeon session.
- **Cleanup**: Calling `/entrance` automatically cleans up "zombie" sessions (unfinished dungeons) for all participating players to prevent DB locks.
