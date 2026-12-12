# Shortcut Services

Shortcut services exist to simplify dashboard creation. Each one calls [`calculate_patch_or_crop`](/integration/services/farming#calculate-patch-or-crop) or [`calculate_farming_contract`](/integration/services/farming#calculate-farming-contract) for a single patch type.

---

## Patch services

Each patch type has its own service: `runelite.<patch type>_patch`.

| Service                       | Needs a crop type |
| ----------------------------- | :---------------: |
| `runelite.herb_patch`         |                   |
| `runelite.allotment_patch`    |        ✅         |
| `runelite.flower_patch`       |                   |
| `runelite.hops_patch`         |        ✅         |
| `runelite.bush_patch`         |        ✅         |
| `runelite.grape_patch`        |                   |
| `runelite.belladonna_patch`   |                   |
| `runelite.mushroom_patch`     |                   |
| `runelite.cactus_patch`       |                   |
| `runelite.potato_cactus_patch`|                   |
| `runelite.seaweed_patch`      |                   |
| `runelite.tree_patch`         |        ✅         |
| `runelite.fruit_tree_patch`   |                   |
| `runelite.hardwood_patch`     |        ✅         |
| `runelite.redwood_patch`      |                   |
| `runelite.celastrus_patch`    |                   |
| `runelite.calquat_patch`      |                   |
| `runelite.crystal_tree_patch` |                   |
| `runelite.spirit_tree_patch`  |                   |
| `runelite.hespori_patch`      |                   |
| `runelite.anima_patch`        |                   |

The crop types per patch type are listed under [`calculate_patch_or_crop`](/integration/services/farming#calculate-patch-or-crop).

### Behavior

- Calculates the completion time
- Sets the patch sensor to `in_progress`, with the completion time and the crop type
- Clears the plugin's `crop_item_id` and `patches` list on the sensor

### Inputs

| Input     | Info                                                                                                                                               |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| username  | Optional, only used if you have more than one device added                                                                                         |
| crop_type | Only if applicable for certain crops. If the service does not have a crop type that means all crops of this patch type have the same growth times. |

### Example

```yaml
action: runelite.hops_patch
data:
  crop_type: wildblood
```

---

## Farming contract shortcuts

Each patch type a Farming Guild contract can ask for has its own service: `runelite.farming_contract_<patch type>`.

- `runelite.farming_contract_herb`
- `runelite.farming_contract_allotment`
- `runelite.farming_contract_flower`
- `runelite.farming_contract_bush`
- `runelite.farming_contract_cactus`
- `runelite.farming_contract_potato_cactus`
- `runelite.farming_contract_tree`
- `runelite.farming_contract_fruit_tree`
- `runelite.farming_contract_redwood`
- `runelite.farming_contract_celastrus`

Same inputs and behavior as the patch services, but they update `sensor.runelite_%username_farming_contract`.

### Example

```yaml
action: runelite.farming_contract_tree
data:
  crop_type: maple
```
