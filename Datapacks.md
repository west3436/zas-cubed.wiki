# Datapacks

Most of what ZAS³ knows about the world is data: the gases, each dimension's open air, how blocks seal and conduct heat, what burns, what harms. Mods ship these files in their own `data/` folder. Servers add or replace them with an ordinary datapack.

| Format | Path | Page |
|---|---|---|
| Gases | `data/<ns>/zas/gas/<path>.json` | [Gases](Datapack-Gases) |
| Gas tags | `data/<ns>/tags/zas/gas/<path>.json` | [Gases](Datapack-Gases#gas-tags) |
| Ambients (a dimension's open air) | `data/<ns>/zas/ambient/<path>.json` | [Ambients](Datapack-Ambients) |
| Geometry overrides | `data/<ns>/zas/geometry_overrides/<path>.json` | [Geometry and heat](Datapack-Geometry-and-Heat) |
| Heat data | `data/<ns>/zas/thermal/<path>.json` | [Geometry and heat](Datapack-Geometry-and-Heat#heat-data) |
| Fuel profiles | `data/<ns>/zas/fuel_profile/<path>.json` | [Fire and reactions](Datapack-Fire-and-Reactions) |
| Block ignition | `data/<ns>/zas/block_ignition/<path>.json` | [Fire and reactions](Datapack-Fire-and-Reactions#block-ignition) |
| Ignition sources | `data/<ns>/zas/ignition_source/<path>.json` | [Fire and reactions](Datapack-Fire-and-Reactions#ignition-sources) |
| Reactions | `data/<ns>/zas/reaction/<path>.json` | [Fire and reactions](Datapack-Fire-and-Reactions#reactions) |
| Hazard profiles | `data/<ns>/zas/hazard_profile/<path>.json` | [Life support](Datapack-Life-Support) |
| Protection | `data/<ns>/zas/protection/<path>.json` | [Life support](Datapack-Life-Support#protection) |
| Mekanism chemical map | `data/<ns>/zas/mekanism_chemical/<path>.json` | [Mekanism](Mekanism#datapack-the-chemical-map) |
| Fluid gases (a fluid tag's gas) | `data/<ns>/zas/fluid_gas/<path>.json` | [Fluid gases](Datapack-Fluid-Gases) |
| Block, item and entity tags | `data/zas/tags/...` | [Tags](Datapack-Tags) |
| Recipes | `data/zas_atmos/recipe/<item>.json` | [Recipes](#recipes) below |

## When files load

| Format | Loads |
|---|---|
| Gases and gas tags | When the server starts. A `/reload` that changes them is logged and applies at the next start, because zones store their gas by the loaded set |
| Everything else | When the server starts and on `/reload` |

A change to geometry overrides, heat data or block ignition gives blocks a new shape, so the zones are rebuilt. Clients receive the server's gas definitions when they join and after each `/reload`, so a server-only datapack is enough.

What data can't say, a script can: with [KubeJS](KubeJS), a pack's server scripts react to zones and fires, change the air, and give a gas a hazard or a dimension its open air from code.

## Recipes

Every recipe of the device mod is an ordinary crafting recipe in `data/zas_atmos/recipe/`. To replace one, ship a file of the same name, such as `data/zas_atmos/recipe/pipe_cap.json`. To remove one, ship a file holding only a failed condition:

```json
{"neoforge:conditions": [{"type": "neoforge:false"}]}
```

Each shipped recipe loads only once every `zas_atmos` item it names exists. An advancement in `data/zas_atmos/advancement/recipes/` unlocks it in the recipe book once a player has one of its ingredients. The recipes themselves are on each item's page, and on [Crafting](Crafting).

The [crafting components](Crafting-Components) are SS13 Framework's: their recipes are `data/ss13_framework/recipe/<item>.json`, in the framework's own data rather than the ZAS³ Atmospherics pack, so they load even with ZAS³ Atmospherics turned off. Override or remove one the same way, under that path. ZAS³'s recipes name them as `ss13_framework:<item>`.

The device mod's recipes, loot tables and tags come in a built-in datapack, **ZAS³ Atmospherics**. It's always on and sits below every other pack, so any datapack overrides it. With ZAS³ Atmospherics turned off in [`zas_atmos-startup.toml`](Server-Configuration#zas_atmos-startuptoml), it isn't loaded.

With Mekanism or Ad Astra installed there is one more for each: **ZAS³ Mekanism** (the chemical map, six gases, their hazards and the MekaSuit's protection) and **ZAS³ Ad Astra** (suit ratings and a mob tag). See [Mekanism](Mekanism#datapack-the-chemical-map) and [Ad Astra](Ad-Astra#the-data-pack).

## Invalid files

An invalid entry in any format is logged as an error naming the file and the field at fault, and skipped. The rest of the pack loads, and the game never crashes over it.

```
Skipping gas definition data/mypack/zas/gas/argon.json: molar_mass: Not a number: "heavy"
Skipping gas tag data/mypack/tags/zas/gas/toxic.json: values: no such gas or gas tag: mypack:chlorine; an entry that may be missing needs "required": false
Skipping geometry override data/mypack/zas/geometry_overrides/sponge.json: sealed_faces: Unknown face 'sideways'; expected down, up, north, south, west or east
Skipping ambient definition data/mypack/zas/ambient/overworld.json: temperature is required
```

Nested fields are named by their path, such as `visibility: color: ...`. Content that is ignored while the rest of a file loads, such as an unknown field, is logged as a warning in the same form. Operators can list the last load's problems in game with [`/zas datapacks`](Commands#datapacks).
