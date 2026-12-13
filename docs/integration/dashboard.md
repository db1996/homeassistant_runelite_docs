# OSRS Hub dashboard

The integration comes with the OSRS Hub: a dashboard that shows everything the integration knows about your account, laid out like the game client.

- The game screen shows your name, world and current activity, with pop-ups for collection log items, achievement diaries and the gem crab.
- The orbs show your hitpoints, prayer, run energy and special attack.
- The side panel has the game's tabs. Each tab shows the sensors for that part of the game.
- The chat box shows messages from the dashboard, such as a level-up.

You don't need to set anything up: every account gets its own sidebar entry.

## Sidebar entry

Each account you add gets a sidebar entry, **OSRS** followed by the account name. It opens the OSRS Hub full screen, at `/osrs-<username>` (for example `/osrs-iron-man-99`).

The entry is on by default. To hide it:

1. Go to **Settings** > **Devices & services** > **RuneLite**.
2. Click **Configure** on the account.
3. Turn off **Show OSRS Hub in the sidebar**.

The chat box of the dashboard also shows these steps when it opens.

## Tabs

| Tab                 | Shows                                                                                   | Needs                                                                                          |
| ------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Skills              | Levels and XP, with boosts                                                              | [Skills](/integration/entities/skills); live updates with **Skill XP** and **Skill boosts**     |
| Quest List          | Quest points and every quest, coloured like in game                                     | [Quests](/integration/entities/quests), **Quest list** in the plugin                           |
| Achievement Diaries | One row per area, with a pip per tier, and the tiers completed out of 48                 | [Achievement diaries](/integration/entities/achievement-diaries)                               |
| Combat Achievements | Points, current tier, progress to the next tier, tasks per tier and the completed tasks | [Combat achievements](/integration/entities/combat-achievements)                               |
| Collection Log      | Obtained out of the total, per tab. **Open collection log** shows every page and item   | [Collection log](/integration/entities/collection-log)                                         |
| Boss log            | Kill counts from the hiscores, in the combat tab                                        | [Activities](/integration/entities/activities)                                                 |
| Inventory           | The items in your inventory                                                             | [Inventory](/integration/entities/inventory); the plugin no longer sends it                    |
| Worn Equipment      | The items you are wearing                                                               | [Equipment](/integration/entities/inventory); the plugin no longer sends it                    |
| Farming             | Every farming timer with its crop and locations, the dailies and Miscellania, and buttons to update them | [Farming](/integration/entities/farming)                                                       |
| Slayer              | Your slayer task                                                                        | [Slayer task](/integration/entities/slayer-task)                                               |
| Status              | Status effects and the aggression timer                                                 | [Status effects](/integration/entities/status-effects), [Aggression](/integration/entities/aggression) |

A tab without synced data shows a short hint about what to turn on in the plugin. The account progress tabs also show when the plugin last synced them.

### Farming window

The Farming tab opens a window with every timer, split over four tabs: **Crops**, **Trees**, **Contract** and **Runs**. Its buttons call the integration's services, so you can keep the timers right from your phone without playing:

- **Crops** and **Trees**: plant a patch (pick the crop where it matters), or mark it as harvested.
- **Contract**: start tracking a new farming contract.
- **Runs**: start the bird house and compost bin timers, change the farming tick offset, mark dailies as done or reset them all, and mark that you visited Miscellania today.

See [Farming & Timers](/integration/services/farming), [Dailies](/integration/services/dailies) and [Kingdom of Miscellania](/integration/services/miscellania) for what each button does.

You can choose which patch types the window shows, and whether each one is shown big (with its crop and every location) or small. These choices are saved to your Home Assistant user, so your computer and phone show the same.

### Settings

The Settings tab has buttons to try the dashboard's pop-ups: a collection log item, a level-up, a combat task and a quest.

## On your own dashboard

The OSRS Hub is also a dashboard card, `custom:osrs-hub-card`, that you can put on any dashboard. The integration serves it, also when the sidebar entry is off.

1. Add the card as a resource. Go to **Settings** > **Dashboards**, open the menu (⋮) > **Resources** > **Add resource**:
   - URL: `/runelite_frontend/osrs-hub-card.js`
   - Resource type: **JavaScript module**
2. Add a manual card to a dashboard:

```yaml
type: custom:osrs-hub-card
username: iron_man_99
```

| Option             | Info                                                                                                  |
| ------------------ | ----------------------------------------------------------------------------------------------------- |
| `username`         | Required, the username as used in the entity IDs, for example `iron_man_99`                           |
| `max_scale`        | Optional, how far the card may be scaled up to fill its space. Default `2`                            |
| `home_text`        | Optional, text on the game screen                                                                     |
| `startup_messages` | Optional, a list of extra lines to show in the chat box when the card opens                           |
| `asset_base`       | Optional, where the card loads its fonts and images from. Defaults to the folder the script is loaded from |

On a narrow screen, such as a phone, the card stacks the side panel below the game screen.

## Item icons

The card shows item icons for the inventory, equipment, farming and the collection log. Home Assistant downloads each icon from RuneLite's servers the first time it is shown, and then keeps it in `<config>/.storage/runelite/item_icons/`. After that, every browser and phone gets it from Home Assistant. No icons come with the integration, so nothing is downloaded if you never open the dashboard.

To download all icons at once, for example so the collection log opens quickly the first time, call the `runelite.prefetch_item_icons` service. It downloads the icon of every item the sensors know about: the synced collection log, farming crops, and the inventory and equipment. Icons that are already cached are skipped.

```yaml
action: runelite.prefetch_item_icons
```

The service returns how many icons it found and what happened to them: `requested`, `already_cached`, `downloaded` and `failed`.

## Credits

- Fonts: [RuneStar fonts](https://github.com/RuneStar/fonts), CC0-1.0.
- Images: from the [Old School RuneScape Wiki](https://oldschool.runescape.wiki/). Game artwork © Jagex.
