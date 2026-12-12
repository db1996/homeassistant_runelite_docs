# Entity Data Services

General services for updating entities. The RuneLite plugin uses `set_multi_entity_data` to send all its updates, but you can call these yourself too.

---

## set_entity_data

Service: `runelite.set_entity_data`

Sets data on one entity of this integration. Only the fields you pass are changed.

### Inputs

| Input     | Info                                                                                         |
| --------- | -------------------------------------------------------------------------------------------- |
| entity_id | Required, the entity to update                                                               |
| ...       | Any of the entity's attributes, for example `completion_time` and `status` for a farming patch |

### Farming fields

For the [farming sensors](/integration/entities/farming):

| Field           | Info                                                                                                                         |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| status          | `in_progress`, `ready`, `not_planted` or `empty`                                                                             |
| completion_time | When the timer finishes. A time without a timezone is taken as UTC                                                           |
| crop_type       | The crop growing, for example `Ranarr`                                                                                       |
| crop_item_id    | Item ID of the crop, used for its icon. Patches and the farming contract                                                     |
| patches         | One entry per patch location: `name`, and optionally `crop`, `item_id`, `state`, `stage`, `stages` and `completion_time`. Patches only |
| patch_type      | Farming contract only: the patch type the contract asks for                                                                  |

When `status` is `in_progress`, the sensor switches to `ready` by itself at `completion_time`.

### Example: farming patch

```yaml
action: runelite.set_entity_data
data:
  entity_id: sensor.runelite_username_herb_patch
  status: in_progress
  completion_time: "2026-12-13T10:20:00+00:00"
  crop_type: Ranarr
  crop_item_id: 257
  patches:
    - name: Catherby
      crop: Ranarr
      item_id: 257
      state: growing
      stage: 2
      stages: 4
      completion_time: "2026-12-13T10:20:00+00:00"
    - name: Ardougne
      state: empty
```

---

## set_multi_entity_data

Service: `runelite.set_multi_entity_data`

Same as `set_entity_data`, for several entities in one call.

### Inputs

| Input    | Info                                                                  |
| -------- | --------------------------------------------------------------------- |
| entities | Required, a list of objects, each with an `entity_id` and its fields |

### Example

``` yaml
action: runelite.set_multi_entity_data
data:
  entities:
    - entity_id: sensor.runelite_username_tree_patch
      status: ready
    - entity_id: sensor.runelite_username_birdhouses
      status: in_progress
      completion_time: "2026-11-12T20:00:00+00:00"
```

---

## fetch_osrs_highscores

Service: `runelite.fetch_osrs_highscores`

Fetches the [skill](/integration/entities/skills) and [activity](/integration/entities/activities) sensors from the OSRS hiscores now, instead of waiting for the 6-hourly update.

### Inputs

| Input    | Info                                                       |
| -------- | ---------------------------------------------------------- |
| Username | Optional, only used if you have more than one device added |
