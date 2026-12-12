# Farming & Timers

Services related to farming timers, crop calculations, and birdhouses.

---

## set_farming_tick_offset

Sets the farming growth tick offset of your account.

This value determines exactly when crops complete. Without it, timing can be inaccurate.

### Inputs

| Input       | Info                                                       |
| ----------- | ---------------------------------------------------------- |
| Username    | Optional, only used if you have more than one device added |
| Tick Offset | Number between -30 and 30                                  |

---

## reset_birdhouses

Sets birdhouse completion to current time + 50 minutes.

### Inputs

| Input    | Info                                                       |
| -------- | ---------------------------------------------------------- |
| Username | Optional, only used if you have more than one device added |

---

## reset_big_compost

Sets compost bin completion to current time + 90 minutes.

### Inputs

| Input    | Info                                                       |
| -------- | ---------------------------------------------------------- |
| Username | Optional, only used if you have more than one device added |

---

## calculate_patch_or_crop

Core calculation service used by most all shortcut services.

Sets:
- Entity state → `in_progress`
- Completion time
- Crop type, when you pass one

It also clears `crop_item_id` and the `patches` list, which come from the plugin and no longer match a crop planted by hand.

The sensor switches to `ready` by itself when the completion time passes, see [Farming & Birdhouses](/integration/entities/farming#switching-to-ready-by-itself).

### Inputs

| Input      | Info                                                                                                |
| ---------- | --------------------------------------------------------------------------------------------------- |
| Username   | Optional, only used if you have more than one device added                                          |
| Patch Type | One of the patch types below                                                                        |
| Crop Type  | If a crop type is provided for a different patch type than above, it overrides the patch type input |

**Patch types:** `herb`, `allotment`, `flower`, `hops`, `bush`, `grape`, `belladonna`, `mushroom`, `cactus`, `potato_cactus`, `seaweed`, `tree`, `fruit_tree`, `hardwood`, `redwood`, `celastrus`, `calquat`, `crystal_tree`, `spirit_tree`, `hespori`, `anima`

**Crop types**, for the patch types where crops grow at different speeds:

| Patch type  | Crop types                                                                                     |
| ----------- | ---------------------------------------------------------------------------------------------- |
| `allotment` | `potato`, `onion`, `cabbage`, `tomato`, `sweetcorn`, `strawberry`, `watermelon`, `snape_grass` |
| `hops`      | `barley`, `hammerstone`, `asgarnian`, `jute`, `yanillian`, `krandorian`, `wildblood`           |
| `bush`      | `redberry`, `cadavaberry`, `dwellberry`, `jangerberry`, `whiteberry`, `poison_ivy`             |
| `tree`      | `oak`, `willow`, `maple`, `yew`, `magic`                                                       |
| `hardwood`  | `teak`, `mahogany`                                                                             |

### Example

```yaml
action: runelite.calculate_patch_or_crop
data:
  patch_type: hops
  crop_type: krandorian
```

---

## calculate_farming_contract

Same as above, but targets the farming contract entity.

### Inputs

Same as `calculate_patch_or_crop`



## Example dashboard

[Here's a yaml example](../examples/calculator-patches.md)