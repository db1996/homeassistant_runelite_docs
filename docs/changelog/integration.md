# Integration changelog

Changes to the Home Assistant integration, newest first. Each version is a [GitHub release](https://github.com/db1996/homeassistant_runelite/releases) that HACS offers as an update.

Many features need the RuneLite plugin to send their data. The **Plugin** line under a release links to the [plugin release](/changelog/runelite-plugin) that sends it.

Look for **⚠️ Action needed** when you update. Those changes can affect your automations or dashboards.

---

## Next release {#next}

### OSRS Hub dashboard

- The integration now comes with the [OSRS Hub](/integration/dashboard), a dashboard laid out like the game client. It shows your skills, quests, diaries, combat achievements, collection log, farming, slayer task and status, and has buttons to update the farming timers, dailies and Miscellania from your phone.
- Every account gets an **OSRS** entry in the sidebar, on by default. To hide it: **Settings** > **Devices & services** > **RuneLite** > **Configure** > **Show OSRS Hub in the sidebar**.
- You can also put it on your own dashboard as the `custom:osrs-hub-card` card. See [On your own dashboard](/integration/dashboard#on-your-own-dashboard).
- Item icons are downloaded once and then served by Home Assistant. New service [`runelite.prefetch_item_icons`](/integration/dashboard#item-icons) downloads them all at once.

### ⚠️ Removed: inventory and equipment {#inventory-removed}

The inventory and equipment sensors are removed. The Plugin Hub doesn't allow the RuneLite plugin to export this much player information, so the plugin no longer sends them ([2026.12.13](/changelog/runelite-plugin#next)). Their entities are removed when Home Assistant starts. Dashboards and automations that use `sensor.runelite_%username_inventory` or `sensor.runelite_%username_equipment` need to be updated.

### Other

- **Configure** on an account opens the new options instead of a broken copy of the setup form.
- The health and prayer sensors store `max_health` and `max_prayer` when the plugin sends them. Before, `max_health` stayed at 0.
- `set_entity_data` and `set_multi_entity_data` ignore fields they don't know, instead of rejecting the whole call. A newer plugin can no longer break all entity updates on an older integration.

**Plugin:** `max_health` and `max_prayer` come with the [next plugin update](/changelog/runelite-plugin#next). The dashboard works with every plugin version.

---

## 2026-12-12 {#v2026-12-12}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2026-12-12)

### ⚠️ Action needed: farming timers now turn ready by themselves {#farming-ready}

After updating, Home Assistant shows a notification that links here.

**Before:** a farming sensor only changed from `in_progress` to `ready` when something set it. That was the RuneLite plugin while you were playing, or a service call. While you weren't playing, the sensor stayed `in_progress` after the crop had grown. To get a notification anyway, you had to compare the `completion_time` attribute with the current time yourself, usually with a template trigger.

**Now:** the sensor switches to `ready` by itself at its `completion_time`, whether or not you are playing. This applies to:

- every farming patch sensor (`sensor.runelite_%username_<patch>_patch`)
- the farming contract (`sensor.runelite_%username_farming_contract`)
- the bird houses (`sensor.runelite_%username_birdhouses`)
- the compost bin (`sensor.runelite_%username_compost_bin`)

After a Home Assistant restart, a timer that finished while Home Assistant was down comes back as `ready` straight away. It doesn't go from `in_progress` to `ready`, so a restart doesn't send your notifications again.

**Do I need to change anything?** Only if your automations look at `completion_time` themselves.

| Your automation                                                                          | What happens now                                                          | What to do                                  |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------- |
| Triggers on the state changing to `ready`                                                | Fires on time, also when you are not playing                              | Nothing                                     |
| Template trigger that checks the state is `in_progress` and `completion_time` has passed | **May stop firing**: the sensor is already `ready` when the template runs | Replace it with a state trigger (see below) |
| Template trigger that only checks `completion_time` has passed                           | Still fires, but you no longer need it                                    | Replace it with a state trigger (see below) |
| Sets the status to `ready` itself, for example with `set_entity_data`                    | No longer needed                                                          | Remove it                                   |

Before, a template trigger per sensor:

```yaml
triggers:
  - trigger: template
    value_template: >
      {{ is_state('sensor.runelite_%username_herb_patch', 'in_progress')
         and state_attr('sensor.runelite_%username_herb_patch', 'completion_time') <= now() }}
  - trigger: template
    value_template: >
      {{ is_state('sensor.runelite_%username_tree_patch', 'in_progress')
         and state_attr('sensor.runelite_%username_tree_patch', 'completion_time') <= now() }}
```

After, one state trigger for all sensors:

```yaml
triggers:
  - trigger: state
    from: in_progress
    to: ready
    entity_id:
      - sensor.runelite_%username_herb_patch
      - sensor.runelite_%username_tree_patch
actions:
  - action: notify.mobile_phone
    data:
      message: "{{ trigger.to_state.name }} is ready: {{ trigger.to_state.attributes.crop_type }}"
```

`from: in_progress` makes sure the automation only fires when a timer finishes, not when you set a sensor to `ready` from another status. For a complete automation for all timers, see the [farming ready notification example](/integration/examples/farming-ready-notification).

Dashboard cards that showed "Ready" once `completion_time` had passed still work. You can now show the state instead.

### ⚠️ Action needed: patch names without underscores

The farming patch sensors' display names no longer have an underscore: "Fruit_tree Patch" is now "Fruit tree Patch". The entity IDs don't change. Only notifications or cards that show or compare the friendly name are affected.

### New farming patch types

- New sensors and [patch services](/integration/services/shortcut-services#patch-services) for **hops**, **grape**, **belladonna**, **crystal tree**, **celastrus** and **calquat**.
- Hop crops for the calculators: barley, hammerstone, asgarnian, jute, yanillian, krandorian and wildblood.
- New [farming contract services](/integration/services/shortcut-services#farming-contract-shortcuts) for **fruit tree** and **celastrus**.

### Crops and patch locations on farming sensors

- Patch sensors now keep the `crop_type` they were planted with, also after a restart.
- New attributes `crop_item_id` (for a crop icon) and `patches` (each patch location with its own crop, state and growth stage). See [Patch locations](/integration/entities/farming#patch-locations).
- [`set_entity_data`](/integration/services/entity-data#farming-fields) and `set_multi_entity_data` accept `crop_item_id` and `patches`.
- Planting by hand through a patch or contract service clears `crop_item_id` and `patches`, so data from an older crop doesn't stay on the sensor.

### Account progress

New sensors for your account progress, kept across restarts:

- [Quests](/integration/entities/quests#quest-list): quest points and the state of every quest
- [Achievement diaries](/integration/entities/achievement-diaries): completed tiers per area
- [Combat achievements](/integration/entities/combat-achievements): points, reward tier and progress per tier
- [Collection log](/integration/entities/collection-log): an overview sensor plus one sensor per tab

They are filled with the new [account progress services](/integration/services/account-progress): `set_quests`, `set_achievement_diaries`, `set_combat_achievements` and `set_collection_log`.

### Other

- A one-time notification after an update when something changed that may need action. It is shown once, and not on a fresh install.

**Plugin:** the [next plugin update](/changelog/runelite-plugin#next) sends the new patch types, the crops and locations, and the account progress. Until it is released, the new patch types are only set by hand, and the account progress sensors stay empty unless you call the services yourself. The "ready by itself" change works with every plugin version.

---

## 2026-11-12 {#v2026-11-12}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2026-11-12)

- [Kingdom of Miscellania](/integration/entities/miscellania): coffer and approval sensors. Between visits they apply the daily upkeep themselves at midnight UTC, and they work out when the coffer or approval drops below your threshold.
- [Miscellania services](/integration/services/miscellania): `miscellania_visited`, `miscellania_set_coffer` and `miscellania_set_approval`.
- [Anima patch](/integration/entities/farming) sensor and `anima_patch` service.
- Fixed the entity IDs of the inventory sensors.

**Plugin:** [next update](/changelog/runelite-plugin#next) (waiting for review on the Plugin Hub).

---

## 2026-10-25 {#v2026-10-25}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2026-10-25)

- [Gem crab events](/integration/triggers/gem-crab): HP threshold and can mine.
- [Event entities](/integration/triggers/#event-entities) for every event, so you can pick them as a trigger in the automation editor.

**Plugin:** gem crab events in the [next update](/changelog/runelite-plugin#next) (waiting for review on the Plugin Hub).

---

## 2026-10-05 {#v2026-10-05}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2026-08-05) (tagged `2026-08-05`)

- [Current activity](/integration/entities/current-activity) sensor: the skill you are working on.

**Plugin:** [2026-10-05](/changelog/runelite-plugin#hub-2026-10-05).

---

## 2026-09-21-1 {#v2026-09-21}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2026-09-21-1)

- Inventory and equipment sensors (removed again in the [next release](#next)).
- [Last quest](/integration/entities/quests#last-quest) sensor and the [quest complete event](/integration/triggers/quest-complete).
- Fixed: `set_entity_data` rejected the last quest sensor's fields.

**Plugin:** quests in [2026-09-13](/changelog/runelite-plugin#hub-2026-09-13), inventory and equipment in [2026-09-28](/changelog/runelite-plugin#hub-2026-09-28).

---

## 2026.08.31-1 {#v2026-08-31}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2026.08.31-1). Thanks to @Pondake for both features.

- [Slayer task](/integration/entities/slayer-task) sensor.
- [Active event](/integration/triggers/idle) when you stop being idle. Both idle events include `idle_ticks`.

**Plugin:** [2026-08-30](/changelog/runelite-plugin#hub-2026-08-30).

---

## 2026.08.26-1 {#v2026-08-26}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2026.08.26-1). Thanks to @Pondake.

- Live XP and levels for the [skill sensors](/integration/entities/skills), sent by the plugin instead of waiting for the hiscores.
- Fixed: skill sensors could show outdated XP.
- Fixed: the hiscores update overwrote the live XP.

**Plugin:** [2026-08-27](/changelog/runelite-plugin#hub-2026-08-27).

---

## 2026.04.14 {#v2026-04-14}

Five small fix releases, `2026.04.14` to [`2026.04.14-5`](https://github.com/db1996/homeassistant_runelite/releases/tag/2026.04.14-5).

- Fixed a type error.
- Fixed a logger warning.
- Fixed entity IDs that should have been attribute IDs.
- Fixed the skill names.

**Plugin:** [2026-04-14](/changelog/runelite-plugin#hub-2026-04-14).

---

## 2025.07.03 {#v2025-07-03}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2025.07.03)

- [Varbit change event](/integration/triggers/varbit-change): get an event when one of the varbits you watch changes.
- [Idle event](/integration/triggers/idle) when you have been idle for a number of ticks.
- The player status sensor turns offline when the plugin hasn't been heard from for 2 minutes.
- All sensors are grouped under a device per account.

**Plugin:** [2026-04-14](/changelog/runelite-plugin#hub-2026-04-14).

---

## 2025.07.02 {#v2025-07-02}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2025.07.02)

- Skill overview dashboard example, with the icons from the wiki.

**Plugin:** [2025-06-30](/changelog/runelite-plugin#hub-2025-06-30) brings the events, skill boosts and the aggression timer.

---

## 2025.07.01 {#v2025-07-01}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2025.07.01)

- [Achievement diary](/integration/triggers/achievement-diary) and [combat task](/integration/triggers/combat-task) events.

**Plugin:** [2025-06-30](/changelog/runelite-plugin#hub-2025-06-30).

---

## 2025.06.9 {#v2025-06-9}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2025.06.9)

- Events: the first one is the [collection log event](/integration/triggers/collection-log).

**Plugin:** [2025-06-30](/changelog/runelite-plugin#hub-2025-06-30).

---

## 2025.06.8 {#v2025-06-8}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2025.06.8)

- [Aggression timer](/integration/entities/aggression) sensor.

**Plugin:** [2025-06-30](/changelog/runelite-plugin#hub-2025-06-30).

---

## 2025.06.07 {#v2025-06-07}

[GitHub release](https://github.com/db1996/homeassistant_runelite/releases/tag/2025.06.07)

- Docs updated for the plugin release that sends the dailies, player stats and online status.

**Plugin:** [2025-06-28](/changelog/runelite-plugin#hub-2025-06-28).

---

## 2025.06.4 to 2025.06.6 {#v2025-06-4}

- Player online status and world sensor (2025.06.4).
- `virtual_level` attribute on the skill sensors, for boosted levels (2025.06.5).
- Full skill overview dashboard example (2025.06.6).

**Plugin:** [2025-06-28](/changelog/runelite-plugin#hub-2025-06-28).

---

## 2025.06.01 to 2025.06.03 {#v2025-06-01}

- [Activity](/integration/entities/activities) sensors from the hiscores, such as boss kill counts (2025.06.01).
- [Dailies](/integration/entities/dailies) sensors, with a service per daily and one to reset them all (2025.06.01).
- Units on the skill sensors, so they can be graphed (2025.06.01).
- Fixed: refetching the OSRS hiscores (2025.06.01).
- [Player stats](/integration/entities/player-status): health, prayer, special attack and run energy, plus poison and venom (2025.06.03).

**Plugin:** [2025-06-28](/changelog/runelite-plugin#hub-2025-06-28).

---

## 2025.05.18 to 2025.05.25 {#v2025-05-18}

- First release: farming patches, the farming contract, bird houses and the farming calculators (2025.05.18).
- [Skill sensors](/integration/entities/skills) from the OSRS hiscores, with a service to refresh them (2025.05.19).
- ⚠️ The sensor IDs were renamed to one naming scheme (2025.05.25).

**Plugin:** [first release, 2025-05-25](/changelog/runelite-plugin#hub-2025-05-25).
