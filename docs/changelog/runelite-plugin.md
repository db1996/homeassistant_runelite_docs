# RuneLite plugin changelog

Changes to the RuneLite plugin, newest first.

The plugin has no version numbers. A new version reaches you when its update to the [RuneLite Plugin Hub](https://github.com/runelite/plugin-hub) is merged, so each release below is named after that date and links to its Plugin Hub pull request. RuneLite installs the update the next time it starts.

Most features also need the Home Assistant integration. The **Integration** line under a release names the [integration release](/changelog/integration) you need.

---

## Next update {#next}

Waiting for review: [plugin-hub#20591](https://github.com/runelite/plugin-hub/pull/20591)

- New **Gem crab HP threshold event**, **HP threshold %** and **Gem crab can mine event** options.
- New **Miscellania** option, with **Miscellania coffer threshold** and **Miscellania approval threshold**: sends the coffer and approval when you visit the kingdom.
- Sends the anima patch.
- Fixes in the inventory tracking.

**Integration:** [2026-11-12](/changelog/integration#v2026-11-12).

---

## 2026-10-05 {#hub-2026-10-05}

[plugin-hub#17849](https://github.com/runelite/plugin-hub/pull/17849)

- New **Activity** option: sends which skill you are working on, read from your animation. Covers gathering and production skills, combat, firemaking, thieving and runecraft.

**Integration:** [2026-10-05](/changelog/integration#v2026-10-05).

---

## 2026-09-28 {#hub-2026-09-28}

[plugin-hub#16876](https://github.com/runelite/plugin-hub/pull/16876)

- New **Inventory** and **Equipment** options.
- Fixed: quests finished long ago were reported as just completed.
- Fixed: updates were sent to `sensor.runelite_null_*` around login and logout.
- Fixed: the offline update was sometimes sent twice.

**Integration:** [2026-09-21-1](/changelog/integration#v2026-09-21).

---

## 2026-09-13 {#hub-2026-09-13}

[plugin-hub#16513](https://github.com/runelite/plugin-hub/pull/16513)

- New **Quest progress** option: sends the quest you are working on, with your quest points and completion counts.
- New **Quest complete events** option. The event includes your quest points.

**Integration:** [2026-09-21-1](/changelog/integration#v2026-09-21).

---

## 2026-08-30 {#hub-2026-08-30}

[plugin-hub#15739](https://github.com/runelite/plugin-hub/pull/15739). Thanks to @Pondake for both features.

- New **Slayer task** option. Needs RuneLite's own Slayer plugin.
- Sends an event when you are active again, with how long you were idle.

**Integration:** [2026.08.31-1](/changelog/integration#v2026-08-31).

---

## 2026-08-27 {#hub-2026-08-27}

[plugin-hub#15545](https://github.com/runelite/plugin-hub/pull/15545)

- New **Skill XP** option: sends XP per skill as you gain it, instead of waiting for the hiscores.

**Integration:** [2026.08.26-1](/changelog/integration#v2026-08-26).

---

## 2026-04-14 {#hub-2026-04-14}

[plugin-hub#11485](https://github.com/runelite/plugin-hub/pull/11485)

- New **Idle events** and **Idle delay (ticks)** options: an event when you have been idle for that many ticks.
- New **Watch VarBit ID** option: an event when one of the varbits you list changes.
- Pings Home Assistant every minute while you are logged in, so the online status turns offline when RuneLite closes.
- Fixed: usernames with dashes.
- Fixed: the aggression timer's area.

**Integration:** [2025.07.03](/changelog/integration#v2025-07-03).

---

## 2025-06-30 {#hub-2025-06-30}

[plugin-hub#8312](https://github.com/runelite/plugin-hub/pull/8312)

- Rebuilt the plugin so each feature has its own tracker.
- New **Collection log events**, **Achievement diary events** and **Combat task events** options.
- New **Aggression timer** and **Skill boosts** options.
- New **Player online status** option.
- Checks the farming patches less often.

**Integration:** [2025.07.01](/changelog/integration#v2025-07-01) or later.

---

## 2025-06-28 {#hub-2025-06-28}

[plugin-hub#8207](https://github.com/runelite/plugin-hub/pull/8207)

- New **Dailies** option.
- New player options: health, prayer, special attack, run energy, and poison and venom.
- Sends your online status and world.
- Each type of entity can be turned on or off. Player stats are off by default.
- The farming patches are one option instead of one per patch.
- Fixed: detecting the battlestaves daily.

**Integration:** [2025.06.03](/changelog/integration#v2025-06-01) or later.

---

## 2025-05-31 {#hub-2025-05-31}

[plugin-hub#8091](https://github.com/runelite/plugin-hub/pull/8091)

- Small fixes.

---

## 2025-05-25 {#hub-2025-05-25}

[plugin-hub#7765](https://github.com/runelite/plugin-hub/pull/7765)

First release on the Plugin Hub:

- Sends the farming patch, farming contract and bird house timers.
- Updates the farming tick offset.

**Integration:** [2025.05.18](/changelog/integration#v2025-05-18) or later.
