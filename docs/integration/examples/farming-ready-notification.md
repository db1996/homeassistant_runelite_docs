# Farming ready notification

The [farming sensors](/integration/entities/farming) switch from `in_progress` to `ready` by themselves when their completion time passes, also when RuneLite isn't running. So a plain state trigger is enough to get a notification for every patch.

A Home Assistant restart doesn't fire this automation again: a timer that finished while Home Assistant was down comes back as `ready` without going through `in_progress`.

Replace `%username` with your username, and remove the sensors you don't want a notification for.

```yaml
alias: RuneLite farming ready
description: Notify when a farming timer is done
mode: queued
triggers:
  - trigger: state
    from: in_progress
    to: ready
    entity_id:
      - sensor.runelite_%username_herb_patch
      - sensor.runelite_%username_allotment_patch
      - sensor.runelite_%username_flower_patch
      - sensor.runelite_%username_hops_patch
      - sensor.runelite_%username_bush_patch
      - sensor.runelite_%username_grape_patch
      - sensor.runelite_%username_belladonna_patch
      - sensor.runelite_%username_mushroom_patch
      - sensor.runelite_%username_cactus_patch
      - sensor.runelite_%username_potato_cactus_patch
      - sensor.runelite_%username_seaweed_patch
      - sensor.runelite_%username_tree_patch
      - sensor.runelite_%username_fruit_tree_patch
      - sensor.runelite_%username_hardwood_patch
      - sensor.runelite_%username_redwood_patch
      - sensor.runelite_%username_celastrus_patch
      - sensor.runelite_%username_calquat_patch
      - sensor.runelite_%username_crystal_tree_patch
      - sensor.runelite_%username_spirit_tree_patch
      - sensor.runelite_%username_hespori_patch
      - sensor.runelite_%username_anima_patch
      - sensor.runelite_%username_farming_contract
      - sensor.runelite_%username_birdhouses
      - sensor.runelite_%username_compost_bin
actions:
  - action: notify.mobile_phone
    data:
      title: Farming
      message: >
        {% set crop = trigger.to_state.attributes.crop_type %}
        {{ trigger.to_state.name }} is ready{{ ': ' ~ crop if crop else '' }}
```

## With a crop icon

If the plugin sent a `crop_item_id`, you can add the crop's icon to the notification. The Home Assistant companion app shows it as an image:

```yaml
actions:
  - action: notify.mobile_phone
    data:
      title: Farming
      message: "{{ trigger.to_state.name }} is ready"
      data:
        image: >
          {% set id = trigger.to_state.attributes.crop_item_id %}
          {{ 'https://static.runelite.net/cache/item/icon/' ~ id ~ '.png' if id else '' }}
```
