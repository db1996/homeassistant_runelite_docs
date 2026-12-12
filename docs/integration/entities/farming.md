# Farming & Birdhouses

These entities track the status, crop and completion time of your farming patches, farming contract, birdhouses and compost bin.

Each patch sensor covers every patch of that type. For example, `herb_patch` is one timer for all your herb patches. With the RuneLite plugin, the sensor also lists each patch location with its own crop and state (see [Patch locations](#patch-locations)).

## Entity IDs

| **Entity ID**                                 | Contract crop |
| --------------------------------------------- | :-----------: |
| sensor.runelite_%username_herb_patch          |      ✅       |
| sensor.runelite_%username_allotment_patch     |      ✅       |
| sensor.runelite_%username_flower_patch        |      ✅       |
| sensor.runelite_%username_hops_patch          |               |
| sensor.runelite_%username_bush_patch          |      ✅       |
| sensor.runelite_%username_grape_patch         |               |
| sensor.runelite_%username_belladonna_patch    |               |
| sensor.runelite_%username_mushroom_patch      |               |
| sensor.runelite_%username_cactus_patch        |      ✅       |
| sensor.runelite_%username_potato_cactus_patch |      ✅       |
| sensor.runelite_%username_seaweed_patch       |               |
| sensor.runelite_%username_tree_patch          |      ✅       |
| sensor.runelite_%username_fruit_tree_patch    |      ✅       |
| sensor.runelite_%username_hardwood_patch      |               |
| sensor.runelite_%username_redwood_patch       |      ✅       |
| sensor.runelite_%username_celastrus_patch     |      ✅       |
| sensor.runelite_%username_calquat_patch       |               |
| sensor.runelite_%username_crystal_tree_patch  |               |
| sensor.runelite_%username_spirit_tree_patch   |               |
| sensor.runelite_%username_hespori_patch       |               |
| sensor.runelite_%username_anima_patch         |               |
| sensor.runelite_%username_farming_contract    |               |
| sensor.runelite_%username_birdhouses          |               |
| sensor.runelite_%username_compost_bin         |               |

"Contract crop" marks the patch types that a Farming Guild contract can ask for. Each of them has a [farming contract shortcut service](/integration/services/shortcut-services#farming-contract-shortcuts).

The display names have no underscores, for example "Fruit tree Patch". The entity IDs keep the underscore.

## State

The state is the status of the timer:

| Status        | Meaning                                                                   |
| ------------- | ------------------------------------------------------------------------- |
| `in_progress` | Growing                                                                   |
| `ready`       | Fully grown                                                               |
| `not_planted` | Nothing planted in any patch of this type (from the plugin)               |
| `empty`       | Harvested (when you set it yourself, for example from a dashboard button) |

The farming contract can also be:

| Status     | Meaning                                                          |
| ---------- | ---------------------------------------------------------------- |
| `empty`    | The contract's patch in the Farming Guild is empty               |
| `occupied` | Another crop is growing in the contract's patch                  |
| `diseased` | The contract crop is diseased                                    |
| `dead`     | The contract crop is dead                                        |

### Switching to ready by itself

A sensor that is `in_progress` switches to `ready` by itself at its `completion_time`. This works without RuneLite running, so a crop you planted and then set from your phone still turns ready on time.

- When the status or completion time changes (from the plugin, a service or `set_entity_data`), the timer is rescheduled.
- After a Home Assistant restart, a timer whose time has already passed comes back as `ready` straight away. It does not go from `in_progress` to `ready`, so a restart does not fire your "ready" automations again.

This makes a plain state trigger enough to get a notification. See the [farming ready notification example](/integration/examples/farming-ready-notification).

Used to compare `completion_time` with the current time in your automations? See the [changelog](/changelog/integration#farming-ready) for how to update them.

## Attributes

All farming sensors have:

- `status`: same as the state
- `completion_time`: when the timer finishes (timezone aware)
- `patch_type`: the patch type, for easier dashboard use

Patch sensors also have:

- `crop_type`: the crop that is growing. Set when you plant through a service with a crop, or by the plugin. With several crops of the same type (for example different herbs), the plugin sends them comma-separated: `Ranarr, Snapdragon`.
- `crop_item_id`: item ID of the crop, sent by the plugin. Use it to show an icon (see the example below).
- `patches`: one entry per patch location, sent by the plugin (see below).
- `cycle_length_minutes`, `global_cycles`, `growth_ticks`, `growth_ticks_days`: growth data used by the calculators.

The farming contract also has `crop_type` (for example `Maple tree`) and `crop_item_id`.

When you plant by hand through one of the [patch services](/integration/services/shortcut-services), `crop_item_id` and `patches` are cleared, so the plugin's data from an older crop doesn't stay on the sensor.

## Patch locations

The `patches` attribute lists every patch location of this type that the plugin knows about:

| Field             | Info                                                                       |
| ----------------- | -------------------------------------------------------------------------- |
| `name`            | Location, for example `Catherby` or `Farming Guild`                        |
| `crop`            | Crop name, for example `Ranarr`. Left out for an empty patch               |
| `item_id`         | Item ID of the crop                                                        |
| `state`           | `growing`, `harvestable`, `diseased`, `dead`, `empty` or `filling`         |
| `stage`, `stages` | Current growth stage and the number of stages. Only while growing          |
| `completion_time` | When this patch is fully grown (ISO time)                                  |

```json
[
  {
    "name": "Catherby",
    "crop": "Ranarr",
    "item_id": 257,
    "state": "growing",
    "stage": 2,
    "stages": 4,
    "completion_time": "2026-12-13T10:20:00+00:00"
  },
  { "name": "Ardougne", "state": "empty" }
]
```

`patches`, `growth_ticks` and `growth_ticks_days` are left out of the recorder, so they don't fill your history database. They are still on the entity and survive a restart.

## Examples

### Crop icon and locations in a markdown card

```yaml
type: markdown
content: |
  {% set s = 'sensor.runelite_%username_herb_patch' %}
  {% set icon = state_attr(s, 'crop_item_id') %}
  {% if icon %}<img src="https://static.runelite.net/cache/item/icon/{{ icon }}.png">{% endif %}
  **Herbs**: {{ states(s) }} {{ state_attr(s, 'crop_type') or '' }}

  {% for p in state_attr(s, 'patches') or [] %}
  - {{ p.name }}: {{ p.crop | default('empty') }} ({{ p.state }}
    {%- if p.state == 'growing' and p.completion_time -%}
    , ready at {{ as_local(as_datetime(p.completion_time | string)).strftime('%H:%M') }}
    {%- endif %})
  {% endfor %}
```

### More examples

- [Farming ready notification](/integration/examples/farming-ready-notification)
- [Simple farming timer dashboard card](/integration/examples/farming-overview)
- [Farming patch calculator dashboard card](/integration/examples/calculator-patches)
