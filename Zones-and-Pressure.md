# Zones and pressure

ZAS³ tracks the air inside sealed rooms. Each sealed room with its own air is a **zone**. Everything outside a zone is **open air**, which never changes.

## Cells

The world's air is counted block by block. An empty block holds 1,000 L of gas: at normal pressure, about 41.6 mol of air. A bottom slab leaves 500 L.

The air updates once a second.

## When a room becomes a zone

A room becomes a zone when **both** are true:

1. **It's enclosed:** sealed on every side. See [What seals](#what-seals).
2. **Its air has changed:** a device added or removed gas, gas leaked in, an [area air controller](Area-Air-Controller) was placed in it, a `/zas gas` command, or a breach from another zone. Under the [Hardcore preset](Presets), lighting a fire or furnace and planting also count.

An enclosed room whose air never changed stays open air. **Breathing doesn't change it.** Under the Normal preset, a sealed room with only players in it never runs out of air.

### Size limit

A sealed space larger than 102,400 blocks counts as open air. That's a hall 5 × 5 chunks wide and 16 blocks high. A server can lower the limit.

Past the build limit or the world border counts as open. A glass roof still encloses a room: sky light doesn't matter.

If a room's edge reaches an unloaded chunk, it can't be checked. It's **unresolved** until the chunk loads.

## What seals

A block seals a face when its solid parts cover that face.

| Seals | Doesn't seal |
|---|---|
| Full blocks, including glass | Leaves |
| Two slabs that fill a block | Fences and fence gates |
| Lines of glass panes or walls: they split a block | Iron bars |
| Water and lava | Scaffolding |
| Honey blocks | Chests and cactus: they leak at the edges |
| Closed doors, trapdoors, [firelocks](Firelock) and [airlocks](Airlock) | Open doors |

### Doors

A door is a boundary between zones.

- **Closed,** it seals.
- **Open,** gas flows through it, but the zones stay separate. Once their air is equal, they share it as one. A harmful trace of gas on one side isn't equal: it spreads through the door until the two rooms are alike.

Opening and closing doors never rebuilds zones, so it costs nothing.

## Changes

- **A wall broken into a sealed room with no zone:** the room joins the zone, bringing open air with it.
- **A wall broken into open air:** the zone vents. See [Venting](#venting).
- **A wall broken into an unresolved space:** the zone pauses until it resolves.
- **Two zones joined:** their air mixes, by volume. A zone split in two shares its air by volume.
- **A block placed in a zone:** its gas stays in the zone, so the pressure rises a little.
- **A chunk unloaded:** the whole zone touching it pauses until it's loaded again.

A zone ends when its air matches the open air:

- A zone open to the outside ends as soon as it's close enough. A gas at half its lowest [hazard threshold](Datapack-Life-Support#hazard-profiles) or more isn't close enough: the room goes on [venting](#venting) until the gas is under that. With [Mekanism](Mekanism#toxic-gases)'s chlorine at the level that knocks a player out, that takes about 4 minutes for a 27-block room through one opening, and about 30 for 216 blocks.
- A sealed zone ends after its air has matched for 60 seconds, unless an area air controller holds it or it holds a gas at half its lowest [hazard threshold](Datapack-Life-Support#hazard-profiles) or more. So a room with a harmful trace of carbon monoxide stays a zone, with its gas.

## Venting

Through each opening, a zone shares part of its difference with what's beyond, each second. Small rooms drain fast and big rooms slowly.

| Room | Openings | Loses each second | Half gone in |
|---|---|---|---|
| 1 block | 1 | 13 % | 5 s |
| 10 blocks | 1 | 4.7 % | 15 s |
| 27 blocks (3 × 3 × 3) | 1 | 2.1 % | 33 s |
| 27 blocks | 2 | 2.9 % | 24 s |
| 27 blocks | 6 or more | 5.4 % | 13 s |
| 125 blocks | 1 | 0.5 % | 2 min |
| 1,000 blocks | 1 | 0.065 % | 18 min |

Two 27-block rooms joined by one opening halve their difference in about 18 s. A server can switch to a faster model where every room loses about 8.7 % a second: see [Server configuration](Server-Configuration#venting).

Rushing air pushes things toward the opening: see [Airflow](Airflow).

## The open air

Each dimension has fixed open air. It never changes, however much gas a room vents into it.

| Dimension | Normal | Hardcore |
|---|---|---|
| Overworld | Air, 101.3 kPa, 20 °C | The same |
| Nether | Air, 101.3 kPa, 40 °C | Hot, CO₂-rich: 12 kPa CO₂, 340 K. Enough CO₂ to incapacitate |
| End | Air, 101.3 kPa, 20 °C | Thin and cold: 40 kPa, 263 K. Too little O₂ to breathe or burn |

**No dimension is vacuum by default.** A breach equalises toward normal air. Pack makers and other mods can add vacuum dimensions: see [Datapack: ambients](Datapack-Ambients). With [Ad Astra](Ad-Astra#planets) installed, its airless planets are vacuum.

## Reading the air

Use an [atmos analyzer](Atmos-Analyzer). It names the zone, or says "Open air" or "Unresolved".
