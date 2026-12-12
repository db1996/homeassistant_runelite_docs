# Services

This integration exposes multiple Home Assistant services to:

- Set timers (farming, birdhouses, compost)
- Update entity states (dailies, patches, Miscellania)
- Store account progress (quests, achievement diaries, combat achievements, collection log)
- Refresh the OSRS hiscores
- Trigger events (notifications, testing)

## Categories

- [Farming & timers](/integration/services/farming)
- [Shortcut services](/integration/services/shortcut-services)
- [Dailies](/integration/services/dailies)
- [Kingdom of Miscellania](/integration/services/miscellania)
- [Account progress](/integration/services/account-progress) (`set_quests`, `set_achievement_diaries`, `set_combat_achievements`, `set_collection_log`)
- [Entity data](/integration/services/entity-data) (`set_entity_data`, `set_multi_entity_data`, `fetch_osrs_highscores`)
- [Item icons](/integration/dashboard#item-icons) (`prefetch_item_icons`)
- [Test event triggers](/integration/services/test-event-triggers)
