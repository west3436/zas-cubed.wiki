# Datapack: tags

ZAS³ reads these ordinary Minecraft tags. Packs and mods add to them with a file at the same path. To take entries out, replace the tag with `"replace": true` and list what should stay. Gas tags are on [Gases](Datapack-Gases#gas-tags).

## Block tags

At `data/zas/tags/block/<name>.json`.

| Tag | Holds by default | Used for |
|---|---|---|
| `#zas:combustion` | fire, soul fire, furnace, blast furnace, smoker, campfires | Blocks that burn the air while lit, at their [fuel profile](Datapack-Fire-and-Reactions)'s power. Under Hardcore, one starting to burn in an enclosed room forms a zone. A block with a boolean `lit` property burns while it's `true`; one without, such as fire, always burns |
| `#zas:plants` | `#zas:crop_plants`, `#zas:leaf_plants` | Under Hardcore, placing one in an enclosed room forms a zone. In a zone, one in the light turns CO₂ into O₂ |
| `#zas:crop_plants` | crops, saplings | Plants that make O₂ at `crop_photosynthesis_rate` ([Presets](Presets)) |
| `#zas:leaf_plants` | leaves | Plants that make O₂ at `leaf_photosynthesis_rate` |
| `#zas:ignition_sources` | the [igniter](Igniter) | Blocks that light a flammable mixture while they're there; with a `lit` property, only while lit |
| `#zas:zone_boundary` | doors, trapdoors, and the device mod's [firelock](Firelock), [airlock](Airlock), [large airlock](Large-Airlock) and door with firelock | They pass gas when open but keep the zones on either side apart. See [Geometry and heat](Datapack-Geometry-and-Heat#zone-boundaries) |
| `#zas:pressure_fragile` | glass blocks and panes (`#c:glass_blocks`, `#c:glass_panes`) | Broken by a pressure difference above `[airflow] pressure_fragile_threshold_kpa` (150 kPa) when `block_pressure_damage` is on. [Reinforced glass](Station-Walls-and-Glass) isn't in it |

Block tags apply from the next block change after `/reload`.

## Item tags

At `data/zas/tags/item/<name>.json`.

| Tag | Holds by default | Used for |
|---|---|---|
| `#zas:shows_hud` | the [atmos analyzer](Atmos-Analyzer) | Held in either hand, shows the [HUD](HUD-and-Sounds) |
| `#zas:shows_readings` | the atmos analyzer | Held in either hand, makes the HUD show all four readings, safe ones too |
| `#ss13_framework:batteries` | the three [batteries](Batteries), and whatever `#zas_atmos:batteries` holds | *Not in 1.2.0.* Items the heater, air conditioner, portables and recharger take as a battery. At `data/ss13_framework/tags/item/batteries.json` |
| `#zas_atmos:batteries` | nothing | Still read, through `#ss13_framework:batteries`. In 1.2.0 it held the batteries itself |

### Other mods' slots

With [Curios or Accessories](Curios-and-Accessories) installed, these tags of theirs say what fits a slot. ZAS³ Atmospherics adds its own items to them, at `data/curios/tags/item/<name>.json` and `data/accessories/tags/item/<name>.json`. With ZAS³ Atmospherics turned off it adds nothing.

| Tag | ZAS³ Atmospherics adds | Slot |
|---|---|---|
| `#curios:back`, `#curios:belt` | empty tank, oxygen tank, air tank, emergency oxygen tank | Curios' back and belt |
| `#curios:head` | breath mask, gas mask | Curios' head |
| `#accessories:back`, `#accessories:belt` | the four tanks | Accessories' back and belt |
| `#accessories:face` | breath mask, gas mask | Accessories' face |

An item you add fits the slot. A tank works there; an item that seals breathing works only in a head slot. Curios also needs the slot given to the player: ZAS³ Atmospherics does that for head, back and belt, at `data/zas_atmos/curios/entities/gear.json`.

## Entity type tags

At `data/zas/tags/entity_type/<name>.json`.

### `#zas:breathers`

Players breathe, and so does every entity type here. A breather's air meter drains while the O₂ at its eyes is too thin, toxic gases harm it, and inside a zone it turns O₂ into CO₂.

- **In:** armadillo, bat, bee, camel, cat, cave spider, chicken, cow, creeper, donkey, evoker, fox, frog, goat, horse, illusioner, llama, mooshroom, mule, ocelot, panda, parrot, pig, pillager, polar bear, rabbit, ravager, sheep, silverfish, sniffer, spider, trader llama, villager, vindicator, wandering trader, warden, witch, wolf.
- **Out:** the undead; golems; water mobs, turtles, axolotls and tadpoles; the natives of the Nether and the End, so Hardcore's air doesn't kill them at home; allays and vexes; slimes and magma cubes; breezes; and anything not alive.

A mob in the tag doesn't spawn naturally where the air would kill it, such as a vacuum. Spawners and spawn eggs still place it there.

### `#zas:atmosphere_immune`

Pressure and temperature harm every living entity, breathing or not, except these: the wither, the ender dragon, the iron golem and the snow golem. An immune entity still breathes if it's a breather. Creative and spectator players are spared every hazard.

- **With [Mekanism](Mekanism#damage) installed,** also `mekanism:robit`.
- **With [Ad Astra](Ad-Astra#mobs) installed,** also every mob in its `#ad_astra:lives_without_oxygen` and `#ad_astra:can_survive_in_space` tags.

### Airflow classes

Airflow moves an entity once the pressure difference at a nearby opening reaches its class's threshold, set in the [server config](Server-Configuration)'s `[airflow]`. Tags are checked in this order:

| Tag | Threshold | Holds |
|---|---|---|
| `#zas:airflow/immune` | never moved | the ender dragon |
| `#zas:airflow/heavy` | 85 kPa | minecarts of every kind, boats, chest boats, armor stands |
| `#zas:airflow/light` | 20 kPa | items, XP orbs, arrows, thrown potions, bottles o' enchanting, ender pearls, eyes of ender, snowballs, eggs, tridents, fishing bobbers, llama spit, wind charges |
| `#zas:airflow/mob` | 65 kPa | players |

A living entity in none of them counts as a mob. Anything else in none of them, such as a painting, is never moved. Entity tags apply from the next game tick or breath check after `/reload`.
