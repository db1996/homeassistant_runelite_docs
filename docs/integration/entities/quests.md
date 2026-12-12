# Quests

Two sensors: one for your whole quest list and one for the quest you are working on.

For an event when a quest is completed, see [Quest Complete Notify](/integration/triggers/quest-complete).

---

## Quest list

Your quest points and the state of every quest.

⚙️ Requires **Quest list** in the RuneLite plugin settings. The plugin sends it when you log in and when a quest's progress changes. It doesn't send `quest_points_total`, or `quest_points`, `members` and `type` per quest. You can also set it yourself with [`runelite.set_quests`](/integration/services/account-progress#set-quests).

### Entity ID

`sensor.runelite_%username_quests`

### State

- Your quest points

### Attributes

- `quest_points`: your quest points
- `quest_points_total`: quest points available in the game
- `completed`: number of quests finished
- `in_progress`: number of quests started
- `not_started`: number of quests not started
- `total`: number of quests in the list
- `quests`: every quest, each with `name`, `state` (`NOT_STARTED`, `IN_PROGRESS` or `FINISHED`), and if sent `quest_points`, `members` and `type`
- `last_synced`: when the data was last updated

The `quests` list is left out of the recorder. It is still on the entity and survives a restart.

### Example: quests you have started

```yaml
type: markdown
content: |
  {% set s = 'sensor.runelite_%username_quests' %}
  **{{ states(s) }} / {{ state_attr(s, 'quest_points_total') }} quest points**,
  {{ state_attr(s, 'completed') }} of {{ state_attr(s, 'total') }} quests done

  {% for q in (state_attr(s, 'quests') or []) | selectattr('state', 'eq', 'IN_PROGRESS') %}
  - {{ q.name }}
  {% endfor %}
```

---

## Last quest

Tracks the quest you are working on.

⚙️ Requires **Quest progress** in the RuneLite plugin settings.

### Entity ID

`sensor.runelite_%username_last_quest`

### State

- The name of the last quest that made progress, or `None`

### Attributes

- `quest`: quest name
- `state`: `NOT_STARTED`, `IN_PROGRESS`, `FINISHED` or `NONE`
- `stage`: progress step within the quest
- `quest_points`: your total quest points
- `completed`: number of quests completed
- `total`: total number of quests
