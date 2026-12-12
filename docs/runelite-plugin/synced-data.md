# What the plugin sends

This page lists what the plugin sends to Home Assistant, when it sends it, and which entities it updates. Each item can be turned on or off on the [Options](/runelite-plugin/options) page.

## How the plugin talks to Home Assistant

The plugin calls Home Assistant services with your long-lived access token:

- **Entity updates** (farming, player status, dailies, ...) are collected and sent together through [`runelite.set_multi_entity_data`](/integration/services/entity-data#set-multi-entity-data). This happens every game tick, or every X ticks with **Global tick throttle**. When an entity changes several times in between, only its latest data is sent.
- **Account progress** (quests, diaries, combat achievements, collection log) is sent through the [account progress services](/integration/services/account-progress).
- **Events** (new collection log item, idle, ...) are sent through the `runelite.trigger_*` services, which fire the [Home Assistant events](/integration/triggers/).

Entity IDs use your character name in lower case, with every character other than a-z, 0-9 and `_` replaced by `_`. `Iron Man 99` becomes `sensor.runelite_iron_man_99_herb_patch`. Add the integration with your character name, so the entity IDs match.

---

## Overview

| Data                  | Option                | When                                              | Service                   | Entities                                                       |
| --------------------- | --------------------- | ------------------------------------------------- | ------------------------- | -------------------------------------------------------------- |
| Farming patches       | Farming patches       | When a patch's timer or crops change              | `set_multi_entity_data`   | [Farming](/integration/entities/farming)                       |
| Farming contract      | Farming contract      | When the contract changes                         | `set_multi_entity_data`   | [Farming](/integration/entities/farming)                       |
| Bird houses           | Bird houses           | When you build or empty bird houses               | `set_multi_entity_data`   | [Farming](/integration/entities/farming)                       |
| Farming tick offset   | Farming tick offset   | When RuneLite works out your offset               | `set_multi_entity_data`   | [Farming tick offset](/integration/entities/farming-tick-offset) |
| Quest list            | Quest list            | On login, and when you complete a quest           | `set_quests`              | [Quests](/integration/entities/quests)                         |
| Achievement diaries   | Achievement diaries   | On login, and when a diary changes                | `set_achievement_diaries` | [Achievement Diaries](/integration/entities/achievement-diaries) |
| Combat achievements   | Combat achievements   | On login, and when you complete a task            | `set_combat_achievements` | [Combat Achievements](/integration/entities/combat-achievements) |
| Collection log        | Collection log        | After you open the collection log in game         | `set_collection_log`      | [Collection Log](/integration/entities/collection-log)         |

The other entity options (player status, skills, inventory, slayer task, Miscellania, ...) are described on the [Options](/runelite-plugin/options) page and the linked entity pages.

---

## Farming

RuneLite knows the state of a patch from the last time you were near it, the same way RuneLite's own Time Tracking plugin does. The plugin turns that into one timer per patch type.

### Per patch type

For each patch type, the plugin sends:

| Field             | Info                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------ |
| `status`          | `in_progress`, `ready` or `not_planted`                                                                |
| `completion_time` | When the last patch of this type is fully grown. With **Prefer soonest completion** on in RuneLite's Time Tracking plugin, when the first one is |
| `crop_type`       | The crops growing, comma-separated, for example `Ranarr, Snapdragon`                                   |
| `crop_item_id`    | Item ID of the first crop, for its icon                                                                |
| `patches`         | One entry per patch location, with its crop, state and growth stage. See [Patch locations](/integration/entities/farming#patch-locations) |

With **Ignore Farming Guild** on, the Farming Guild patches are left out of the timer and the location list.

The timer switches to `ready` in Home Assistant by itself when `completion_time` passes, also when you are not playing. You don't need to log in to get a "ready" notification.

### Patch types

The plugin updates these sensors: herb, allotment, flower, hops, bush, grape, belladonna, mushroom, cactus, seaweed, tree, fruit tree, hardwood, redwood, celastrus, calquat, crystal tree, spirit tree, hespori and anima, plus the compost bin.

RuneLite tracks cactus and potato cactus together, so both are sent as `cactus_patch`. The `potato_cactus_patch` sensor is only set by hand, with [`runelite.potato_cactus_patch`](/integration/services/shortcut-services#patch-services).

### Farming contract

For the farming contract, the plugin sends `status`, `completion_time`, `patch_type`, `crop_type` (for example `Maple tree`) and `crop_item_id`.

---

## Quest list

Sent when you log in, once the quest list has loaded, and again when you complete a quest. It contains:

- your quest points, and the quest points available in the game
- every quest with its state: `NOT_STARTED`, `IN_PROGRESS` or `FINISHED`

The plugin always sends the full list.

## Achievement diaries

Sent when you log in, and again when a diary changes. It contains, for each of the 12 areas and 4 tiers, whether the tier is complete, and the number of tasks done where the game provides it.

## Combat achievements

Sent when you log in, and again when you complete a task. It contains:

- your combat achievement points
- per tier: the tasks completed, the tasks in that tier, and the points needed to unlock the tier's rewards
- the names of all completed tasks

From the points and the thresholds, the integration works out your current reward tier and the points to the next one.

## Collection log

RuneLite can only read your collection log while it is open in game, so it is synced after you open it. To sync everything, open the collection log and click through its tabs.

The plugin sends:

- the totals at the top of the log (unique items obtained, and in total)
- per page: the items you have, every item on the page, and the kill count

Pages are stored one by one, so pages you haven't opened yet keep their last synced data.
