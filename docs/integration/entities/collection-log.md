# Collection Log

Your collection log: an overview sensor with the totals, and one sensor per tab with the pages and items.

⚙️ Requires **Collection log** in the RuneLite plugin settings. RuneLite can only read the collection log while it is open, so **open the collection log in game once to sync it**. See [What the plugin sends](/runelite-plugin/synced-data#collection-log). You can also set it yourself with [`runelite.set_collection_log`](/integration/services/account-progress#set-collection-log).

For an event when you get a new item, see [Collection Log Notify](/integration/triggers/collection-log).

## Entity IDs

| **Entity ID**                                      | State                                       |
| -------------------------------------------------- | ------------------------------------------- |
| sensor.runelite_%username_collection_log           | Unique items obtained in the whole log      |
| sensor.runelite_%username_collection_log_bosses    | Items obtained on this tab's synced pages   |
| sensor.runelite_%username_collection_log_raids     | Items obtained on this tab's synced pages   |
| sensor.runelite_%username_collection_log_clues     | Items obtained on this tab's synced pages   |
| sensor.runelite_%username_collection_log_minigames | Items obtained on this tab's synced pages   |
| sensor.runelite_%username_collection_log_other     | Items obtained on this tab's synced pages   |

---

## Overview sensor

### Attributes

- `obtained`: unique items obtained (same as the state)
- `total`: unique items in the collection log
- `percent`: `obtained` as a percentage of `total`
- `tabs`: per tab: `obtained`, `total` and `pages_synced`, taken from the tab sensors
- `last_synced`: when the data was last updated

`obtained` and `total` are the numbers at the top of the collection log in game. The per-tab numbers only count the pages that have been synced so far.

---

## Tab sensors

One sensor per tab: Bosses, Raids, Clues, Minigames and Other. Each page is stored by name, so pages can be synced one at a time.

### Attributes

- `tab`: the tab name
- `obtained`: items obtained, added up over the synced pages (same as the state)
- `total`: items on the synced pages
- `pages_synced`: number of pages stored
- `pages`: per page name:
  - `obtained`, `total`: items obtained and items on the page
  - `kill_count`, `kill_count_name`: for example `52` and `Vorkath kills`. Not sent by the plugin; only when you call the service yourself
  - `items`: the items obtained, each with `id`, `name` and `quantity`
  - `item_ids`: every item on the page, obtained or not
- `last_synced`: when the data was last updated

```json
{
  "Vorkath": {
    "obtained": 1,
    "total": 5,
    "kill_count": 52,
    "kill_count_name": "Vorkath kills",
    "items": [{ "id": 22006, "name": "Skeletal visage", "quantity": 1 }],
    "item_ids": [22006, 11286, 22106, 21907, 22111]
  }
}
```

The `pages` attribute is left out of the recorder. It is still on the entity and survives a restart.

---

## Examples

### Overview per tab

```yaml
type: markdown
content: |
  {% set s = 'sensor.runelite_%username_collection_log' %}
  **{{ states(s) }} / {{ state_attr(s, 'total') }}** ({{ state_attr(s, 'percent') }}%)

  {% for tab, t in (state_attr(s, 'tabs') or {}).items() %}
  - {{ tab }}: {{ t.obtained }} / {{ t.total }}
  {% endfor %}
```

### Items still missing on a page

`item_ids` lists every item on the page and `items` the ones you have, so the difference is what you are missing:

```yaml
type: markdown
content: |
  {% set page = state_attr('sensor.runelite_%username_collection_log_bosses', 'pages')['Vorkath'] %}
  {% set have = page['items'] | map(attribute='id') | list %}
  {% for id in page['item_ids'] if id not in have %}<img src="https://static.runelite.net/cache/item/icon/{{ id }}.png">{% endfor %}
```
