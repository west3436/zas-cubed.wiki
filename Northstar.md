# Create: Northstar – Redux

With [Create: Northstar – Redux](https://modrinth.com/mod/northstar-redux) installed, ZAS³ decides who can breathe and what the air does to them, on Northstar's planets as everywhere else. Northstar's own blocks see ZAS³'s rooms as sealed.

| | |
|---|---|
| Supported | Northstar 0.6.6 and newer, for Minecraft 1.21.1 |
| Older Northstar | The adapter stays off, with one warning in the log. Both mods then run side by side, unconnected |
| Extra download | None. The adapter is in the ZAS³ jar |
| Without Northstar | Nothing here loads |

## What changes

- **One source of harm.** Northstar's own suffocation, freezing and burning of living things is off. ZAS³'s [hazards](Breathing-and-Hazards) apply instead.
- **A sealed, pressurised room is breathable** on any planet, with no oxygen sealer.
- **Rooms are oxygen to Northstar's blocks.** In a [zone](Zones-and-Pressure) with 16 kPa of O₂ or more, torches, lanterns, campfires and furnaces burn, the combustion engine runs and the oxygen detector reads oxygen. A block in a room's wall counts too.
- **What they burn comes out of the room.** Northstar's oxygen use, in mB, is taken from the room's O₂ at the `[units]` [server setting](Server-Configuration), 1 L per mB by default.
- **Northstar's blocks feel the room's temperature,** not the planet's: water in a warm room on the Moon stays water. A Northstar temperature regulator changes nothing in a room; heat or cool the room itself.
- **Blocks catch up** when a room is made, merged, split, breached, sealed or gone, and within a second of its O₂ rising past 16 kPa or falling below it.

## Planets

Each of Northstar's planets gets its open air from Northstar's own planet data: its pressure, shared equally among the fluids it lists, at its average temperature.

| Planet | Open air |
|---|---|
| Moon | Vacuum, 90 K |
| Mars | 0.61 kPa of CO₂, 173 K |
| Venus | 9,200 kPa of CO₂, 737 K |
| Mercury | Vacuum, 390 K |
| Every orbit | Vacuum, 3 K |

- **Oxygen** in Northstar's data is standard air's mix: 79 % N₂ and 21 % O₂. Carbon is CO₂; hydrogen and methane are themselves; any other fluid counts as N₂.
- **The same under both [presets](Presets).**
- **Planets a datapack adds to Northstar** get theirs the same way.
- **A datapack [ambient](Datapack-Ambients) for the dimension wins,** as does another mod's own air for it. The Overworld keeps ZAS³'s.

## Northstar's oxygen sealers

| Preset | A sealer's area, outside a zone |
|---|---|
| Normal | Breathable: standard air at the temperature Northstar gives the spot, its temperature regulator's or the planet's |
| Hardcore | The planet's open air. Only a ZAS³ zone is breathable |

A sealer adds no gas. Inside a zone the zone's air counts.

## Suits

Northstar's suits protect as ZAS³'s do. Wear all four pieces: see [How protection adds up](Suits-and-Internals#how-protection-adds-up).

| Suit | Seals breathing | Pressure | Temperature |
|---|---|---|---|
| Iron space suit | Helmet | Low, down to vacuum | 0 to 573 K |
| Martian steel space suit | Helmet | All | All |

### Suit oxygen

The oxygen in the chest piece is a tank for [internals](Suits-and-Internals#internals) that is **always on**, as with [Ad Astra's suits](Ad-Astra#suit-oxygen).

| | |
|---|---|
| Needs | A helmet that seals, and a chest piece holding oxygen |
| 1800 mB, a new suit's full store | 17.5 mol of O₂, the same as one O₂ tank. A store enlarged with Capacity holds more |
| Output | 21.3 kPa |
| Too low to breathe from | Under 63 mB. You then breathe the air around you |

Fill it with Northstar's machines, as before.

## Mobs

Northstar's own mobs, those of the Moon, Mars, Venus and Mercury and the frozen zombie, are in [`#zas:atmosphere_immune`](Datapack-Tags#zasatmosphere_immune): pressure and temperature don't harm them. Vanilla mobs aren't.

## The data pack

The suit ratings and the mob tag are in a built-in data pack, **ZAS³ Northstar**. It's always on and sits below every other pack, so a datapack overrides any file in it:

| File | Holds |
|---|---|
| `data/zas/zas/protection/northstar_iron_space_suit.json`, `northstar_iron_space_helmet.json` | The iron space suit's [protection](Datapack-Life-Support#protection) |
| `data/zas/zas/protection/northstar_martian_steel_space_suit.json`, `northstar_martian_steel_space_helmet.json` | The martian steel space suit's |
| `data/zas/tags/entity_type/atmosphere_immune.json` | Northstar's mobs |
