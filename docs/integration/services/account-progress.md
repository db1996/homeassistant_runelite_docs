# Account Progress

Services that store your quests, achievement diaries, combat achievements and collection log on their [sensors](#sensors).

The RuneLite plugin reads this data from the game and calls these services for you (see [What the plugin sends](/runelite-plugin/synced-data)). You can also call them yourself, for example to fill the sensors before you have logged in with the plugin, or to test a dashboard.

Every service takes an optional `username`. Leave it out if you only have one account added.

## Sensors

| Service                   | Sensor                                                                     |
| ------------------------- | -------------------------------------------------------------------------- |
| `set_quests`              | [sensor.runelite_%username_quests](/integration/entities/quests)           |
| `set_achievement_diaries` | [sensor.runelite_%username_achievement_diaries](/integration/entities/achievement-diaries) |
| `set_combat_achievements` | [sensor.runelite_%username_combat_achievements](/integration/entities/combat-achievements) |
| `set_collection_log`      | [sensor.runelite_%username_collection_log and its tab sensors](/integration/entities/collection-log) |

---

## set_quests

Service: `runelite.set_quests`

Stores your quest points and the state of each quest. The sensor counts the completed, started and not started quests itself.

### Inputs

| Input              | Info                                                                                                                       |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| username           | Optional, only used if you have more than one device added                                                                 |
| quest_points       | Optional, your quest points                                                                                                |
| quest_points_total | Optional, quest points available in the game                                                                               |
| quests             | Optional, list of quests. Each has `name` and `state` (`NOT_STARTED`, `IN_PROGRESS` or `FINISHED`), and optionally `quest_points`, `members` and `type` |
| replace            | Optional, default `true`: the list sent is your full quest list. With `false`, only the quests sent are updated             |

### Example: full list

```yaml
action: runelite.set_quests
data:
  quest_points: 150
  quest_points_total: 300
  quests:
    - name: Cook's Assistant
      state: FINISHED
      quest_points: 1
      members: false
    - name: Dragon Slayer I
      state: IN_PROGRESS
      quest_points: 2
      members: false
```

### Example: one quest finished

```yaml
action: runelite.set_quests
data:
  quest_points: 152
  replace: false
  quests:
    - name: Dragon Slayer I
      state: FINISHED
```

---

## set_achievement_diaries

Service: `runelite.set_achievement_diaries`

Stores which diary tiers are complete. Entries are merged, so you can send one area or one tier at a time.

### Inputs

| Input    | Info                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| username | Optional, only used if you have more than one device added                                                                   |
| diaries  | Required, list of tiers. Each has `area`, `tier` (`easy`, `medium`, `hard` or `elite`) and `complete`, and optionally `tasks_completed` and `tasks_total` |

`area` must be one of: Ardougne, Desert, Falador, Fremennik, Kandarin, Karamja, Kourend & Kebos, Lumbridge & Draynor, Morytania, Varrock, Western Provinces, Wilderness.

### Example

```yaml
action: runelite.set_achievement_diaries
data:
  diaries:
    - area: Ardougne
      tier: easy
      complete: true
      tasks_completed: 10
      tasks_total: 10
    - area: Ardougne
      tier: medium
      complete: false
      tasks_completed: 7
      tasks_total: 12
    - area: Varrock
      tier: elite
      complete: true
```

---

## set_combat_achievements

Service: `runelite.set_combat_achievements`

Stores your combat achievement points, progress per tier and the tasks you have completed. Tiers are merged, so you can send one tier at a time.

### Inputs

| Input           | Info                                                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| username        | Optional, only used if you have more than one device added                                                                                 |
| points          | Optional, your combat achievement points                                                                                                   |
| tiers           | Optional, list of tiers. Each has `tier` (`easy`, `medium`, `hard`, `elite`, `master` or `grandmaster`), and optionally `completed`, `total` and `points_required` |
| completed_tasks | Optional, names of every completed task. Replaces the stored list                                                                          |

`points_required` is the number of points needed to unlock that tier's rewards. With it, the sensor works out your current tier, the next tier and the points you still need.

### Example

```yaml
action: runelite.set_combat_achievements
data:
  points: 520
  tiers:
    - tier: easy
      completed: 33
      total: 33
      points_required: 33
    - tier: medium
      completed: 41
      total: 41
      points_required: 115
    - tier: hard
      completed: 52
      total: 64
      points_required: 304
    - tier: elite
      completed: 20
      total: 98
      points_required: 1044
  completed_tasks:
    - Whack-a-Mole
    - Noxious Foe
```

---

## set_collection_log

Service: `runelite.set_collection_log`

Stores the collection log totals and, optionally, the pages of one tab. Pages are merged by name, so you can send one page at a time.

### Inputs

| Input    | Info                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------ |
| username | Optional, only used if you have more than one device added                                             |
| obtained | Optional, unique items obtained in the whole collection log                                            |
| total    | Optional, unique items in the whole collection log                                                     |
| tab      | Optional, the tab the pages belong to: `Bosses`, `Raids`, `Clues`, `Minigames` or `Other`              |
| pages    | Optional, list of pages of that tab (see below)                                                        |
| replace  | Optional, default `false`. With `true`, the tab's stored pages are cleared before the pages sent are stored |

Each page has:

| Field             | Info                                                                                          |
| ----------------- | --------------------------------------------------------------------------------------------- |
| `name`            | Required, the page name, for example `Vorkath`                                                |
| `obtained`        | Optional, items obtained on the page. Counted from `items` if left out                        |
| `total`           | Optional, items on the page. Counted from `item_ids` if left out                              |
| `kill_count`      | Optional, for example `52`                                                                    |
| `kill_count_name` | Optional, for example `Vorkath kills`                                                         |
| `items`           | Optional, the items obtained, each with `id`, and optionally `name` and `quantity` (default 1) |
| `item_ids`        | Optional, every item on the page, obtained or not. Lets a dashboard show the missing items    |

After every call, the overview sensor's `tabs` attribute is updated with the counts of each tab sensor.

### Example: totals only

```yaml
action: runelite.set_collection_log
data:
  obtained: 512
  total: 1699
```

### Example: one page

```yaml
action: runelite.set_collection_log
data:
  tab: Bosses
  pages:
    - name: Vorkath
      kill_count: 52
      kill_count_name: Vorkath kills
      items:
        - id: 22006
          name: Skeletal visage
          quantity: 1
      item_ids: [22006, 11286, 22106, 21907, 22111]
```

### Example: clear a tab

```yaml
action: runelite.set_collection_log
data:
  tab: Raids
  replace: true
```
