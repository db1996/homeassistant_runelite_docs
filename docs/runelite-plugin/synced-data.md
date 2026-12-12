# What the plugin sends

This page lists what the plugin sends to Home Assistant, when it sends it, and which entities it updates. Each item can be turned on or off on the [Options](/runelite-plugin/options) page.

## How the plugin talks to Home Assistant

The plugin calls Home Assistant services with your long-lived access token:

- **Entity updates** (farming, player status, dailies, ...) are collected and sent together through [`runelite.set_multi_entity_data`](/integration/services/entity-data#set-multi-entity-data). This happens every game tick, or every X ticks with **Global tick throttle**. When an entity changes several times in between, only its latest data is sent.
- **Account progress** (quests, diaries, combat achievements, collection log) is sent through the [account progress services](/integration/services/account-progress).
- **Events** (new collection log item, idle, ...) are sent through the `runelite.trigger_*` services, which fire the [Home Assistant events](/integration/triggers/).

Entity IDs use your character name in lower case, with every character other than a-z and 0-9 replaced by `_`. `Iron Man 99` becomes `sensor.runelite_iron_man_99_herb_patch`. Add the integration with your character name, so the entity IDs match. The account progress services also send this name, so each account updates its own sensors.

---

## Overview

| Data                  | Option                | When                                              | Service                   | Entities                                                       |
| --------------------- | --------------------- | ------------------------------------------------- | ------------------------- | -------------------------------------------------------------- |
| Farming patches       | Farming patches       | When a patch's timer or crops change              | `set_multi_entity_data`   | [Farming](/integration/entities/farming)                       |
| Farming contract      | Farming contract      | When the contract changes                         | `set_multi_entity_data`   | [Farming](/integration/entities/farming)                       |
| Bird houses           | Bird houses           | When you build or empty bird houses               | `set_multi_entity_data`   | [Farming](/integration/entities/farming)                       |
| Farming tick offset   | Farming tick offset   | When RuneLite works out your offset               | `set_multi_entity_data`   | [Farming tick offset](/integration/entities/farming-tick-offset) |
| Quest list            | Quest list            | On login, and when a quest's progress changes     | `set_quests`              | [Quests](/integration/entities/quests)                         |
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
| `crop_type`       | The crops growing, comma-separated, for example `Ranarr, Snapdragon`. Needs **Farming crops and locations** |
| `crop_item_id`    | Item ID of the first crop, for its icon. Needs **Farming crops and locations**                         |
| `patches`         | One entry per patch location, with its crop, state and growth stage. See [Patch locations](/integration/entities/farming#patch-locations). Needs **Farming crops and locations** |

A patch type is sent again when its timer changes, and also when its crops or the state of a location change.

With **Ignore Farming Guild** on, the Farming Guild patches are left out of the timer and the location list.

The timer switches to `ready` in Home Assistant by itself when `completion_time` passes, also when you are not playing. You don't need to log in to get a "ready" notification.

### Patch types

The plugin updates these sensors: herb, allotment, flower, hops, bush, grape, belladonna, mushroom, cactus, seaweed, tree, fruit tree, hardwood, redwood, celastrus, calquat, crystal tree, spirit tree, hespori and anima, plus the compost bin.

RuneLite tracks cactus and potato cactus together, so both are sent as `cactus_patch`. The `potato_cactus_patch` sensor is only set by hand, with [`runelite.potato_cactus_patch`](/integration/services/shortcut-services#patch-services).

### Farming contract

For the farming contract, the plugin sends `status`, `completion_time`, `patch_type`, `crop_type` (for example `Maple tree`) and `crop_item_id`. Besides `in_progress` and `ready`, the status can be `empty`, `occupied` (another crop is in the contract's patch), `diseased` or `dead`.

---

## Quest list

Sent a few seconds after you log in, and again when a quest's progress changes. It contains:

- your quest points
- every quest and miniquest with its state: `NOT_STARTED`, `IN_PROGRESS` or `FINISHED`

The plugin always sends the full list, and only when something in it changed. It doesn't send the quest points per quest or whether a quest is members only.

## Achievement diaries

Sent a few seconds after you log in, and again when you complete a diary tier. It contains, for each of the 12 areas and 4 tiers, whether the tier is complete. The number of tasks done per tier isn't sent.

## Combat achievements

Sent a few seconds after you log in, and again when your points change. It contains:

- your combat achievement points
- per tier: the tasks completed, the tasks in that tier, and the points needed to unlock the tier's rewards
- the names of all completed tasks

From the points and the thresholds, the integration works out your current reward tier and the points to the next one.

## Collection log

RuneLite can only read your collection log while it is open in game. **Open the collection log once to sync it.**

- When you open it, the plugin opens the log's search for a moment. The search shows every item, which lets the plugin read the whole log at once, without clicking through the tabs.
- When it's done, the chat box says "Home Assistant: collection log synced".
- Until your first sync, the chat box reminds you after you log in.
- The plugin syncs once per login, and again the next time you open the log after you get a new item.

A sync sends, per tab, every page with the items you have (with their quantity) and every item on the page. Kill counts aren't sent.

The totals at the top of the log (unique items obtained, and in total) are sent on their own as well, whenever they change. They stay up to date between syncs, also without opening the log.
