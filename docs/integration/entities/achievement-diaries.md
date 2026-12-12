# Achievement Diaries

Which achievement diary tiers you have completed, per area.

⚙️ Requires **Achievement diaries** in the RuneLite plugin settings. The plugin sends it when you log in and when you complete a tier. It sends whether each tier is complete, not the task counts. You can also set it yourself with [`runelite.set_achievement_diaries`](/integration/services/account-progress#set-achievement-diaries).

For an event when you finish a diary tier, see [Achievement Diary Notify](/integration/triggers/achievement-diary).

## Entity ID

`sensor.runelite_%username_achievement_diaries`

## State

- The number of completed tiers, out of 48 (12 areas × 4 tiers)

## Attributes

- `completed_tiers`: same as the state
- `total_tiers`: number of tiers (48)
- `diaries`: per area, per tier: `complete`, `tasks_completed` and `tasks_total` (the task counts are `null` when they weren't sent)
- `last_synced`: when the data was last updated

The areas are: Ardougne, Desert, Falador, Fremennik, Kandarin, Karamja, Kourend & Kebos, Lumbridge & Draynor, Morytania, Varrock, Western Provinces and Wilderness. The tiers are `easy`, `medium`, `hard` and `elite`.

```json
{
  "Ardougne": {
    "easy": { "complete": true, "tasks_completed": 10, "tasks_total": 10 },
    "medium": { "complete": false, "tasks_completed": 7, "tasks_total": 12 },
    "hard": { "complete": false, "tasks_completed": null, "tasks_total": null },
    "elite": { "complete": false, "tasks_completed": null, "tasks_total": null }
  }
}
```

The `diaries` attribute is left out of the recorder. It is still on the entity and survives a restart.

## Example: diary grid

```yaml
type: markdown
content: |
  {% set s = 'sensor.runelite_%username_achievement_diaries' %}
  **{{ states(s) }} / {{ state_attr(s, 'total_tiers') }} tiers done**

  | Area | Easy | Medium | Hard | Elite |
  |---|:-:|:-:|:-:|:-:|
  {% for area, tiers in (state_attr(s, 'diaries') or {}).items() -%}
  | {{ area }} {% for t in ['easy', 'medium', 'hard', 'elite'] -%}
  | {{ '✅' if tiers[t].complete else '⬜' }} {% endfor %}|
  {% endfor %}
```
