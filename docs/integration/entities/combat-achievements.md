# Combat Achievements

Your combat achievement points, the reward tier you have unlocked, and your progress per tier.

⚙️ Requires **Combat achievements** in the RuneLite plugin settings. The plugin sends it when you log in and when you complete a task. You can also set it yourself with [`runelite.set_combat_achievements`](/integration/services/account-progress#set-combat-achievements).

For an event when you complete a task, see [Combat Task Notify](/integration/triggers/combat-task).

## Entity ID

`sensor.runelite_%username_combat_achievements`

## State

- Your combat achievement points

## Attributes

- `points`: same as the state
- `current_tier`: the highest reward tier you have unlocked, for example `elite`
- `next_tier`: the next reward tier
- `points_to_next_tier`: points still needed for the next tier
- `tasks_completed`: tasks completed, added up over all tiers
- `tasks_total`: tasks in the game, added up over all tiers
- `tiers`: per tier (`easy`, `medium`, `hard`, `elite`, `master`, `grandmaster`): `completed`, `total` and `points_required`
- `completed_tasks`: names of every completed task
- `last_synced`: when the data was last updated

`current_tier`, `next_tier` and `points_to_next_tier` are worked out from `points` and each tier's `points_required`. They stay empty until the thresholds have been sent.

The `completed_tasks` list is left out of the recorder. It is still on the entity and survives a restart.

## Example: progress to the next tier

```yaml
type: markdown
content: |
  {% set s = 'sensor.runelite_%username_combat_achievements' %}
  {% set next = state_attr(s, 'next_tier') %}
  **{{ states(s) }} points**, {{ state_attr(s, 'current_tier') or 'no' }} tier unlocked

  {% if next %}
  {{ state_attr(s, 'points_to_next_tier') }} points to {{ next }}
  {% endif %}

  {% for name, t in (state_attr(s, 'tiers') or {}).items() if t.total %}
  - {{ name | capitalize }}: {{ t.completed }} / {{ t.total }}
  {% endfor %}
```
