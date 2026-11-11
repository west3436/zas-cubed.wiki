# Ad Astra

With [Ad Astra](https://modrinth.com/mod/ad-astra) installed, ZAS³ decides who can breathe and what the air does to them, on Ad Astra's planets as everywhere else. Ad Astra's rockets, machines and planets work as before.

| | |
|---|---|
| Supported | Ad Astra 1.16.26 and later 1.16 versions, for Minecraft 1.21.1 |
| Any other version | The adapter stays off, with one warning in the log. Both mods then run side by side, unconnected |
| Extra download | None. The adapter is in the ZAS³ jar |
| Without Ad Astra | Nothing here loads |

## What changes

- **One source of harm.** Ad Astra's own oxygen, freezing and burning damage is off. ZAS³'s [hazards](Breathing-and-Hazards) apply instead.
- **Ad Astra's oxygen check is ZAS³'s.** Its HUD and its sound say "oxygen" where ZAS³ says you can breathe, and "no oxygen" where it says you can't.
- **A sealed, pressurised room is breathable** on any planet, with no oxygen distributor.
- **Where a zone's air reaches,** Ad Astra leaves water, plants and fires alone: in the [zone](Zones-and-Pressure) and on the blocks next to it.
- **Torches and lanterns** can be placed in a zone whose air can keep a flame.

## Planets

Each of Ad Astra's planets gets its open air from Ad Astra's own planet file:

| Planet's `oxygen` | Open air |
|---|---|
| `true` | Standard air: 101.325 kPa, 79 % N₂ and 21 % O₂, at the planet's temperature |
| `false` | Vacuum at the planet's temperature |

| Planet | Open air |
|---|---|
| Moon | Vacuum, 100 K |
| Mars | Vacuum, 208 K |
| Mercury | Vacuum, 440 K |
| Venus | Vacuum, 737 K |
| Glacio | Standard air, 253 K |
| Every orbit | Vacuum, 3 K |

- **The same under both [presets](Presets).**
- **Planets a datapack adds to Ad Astra** get theirs the same way.
- **A datapack [ambient](Datapack-Ambients) for the dimension wins,** as does another mod's own air for it. The Overworld keeps ZAS³'s.

## Oxygen distributors

The adapter has two modes for the areas Ad Astra's oxygen distributors fill:

| Mode | A distributor's area, outside a zone |
|---|---|
| Cooperative | Breathable: standard air at 295 K for anything alive in it |
| Authoritative | The planet's open air. Only a ZAS³ zone is breathable |

- **Default:** Cooperative under the Normal preset, Authoritative under Hardcore.
- **Inside a zone the zone's air counts,** in both modes.
- **A distributor adds no gas.** The [HUD](HUD-and-Sounds), an [analyzer](Atmos-Analyzer) and [`/zas life`](Commands#life-support) show the air you count as being in; the analyzer's Target row says "Local air". `/zas at` still reads the planet's open air.

Set the mode in `zas-adastra-server.toml`, a [server config](Server-Configuration): `config/`, or `<world>/serverconfig/` for one world. The file exists only with Ad Astra installed.

| Key | Default | Meaning |
|---|---|---|
| `mode` | `PRESET` | `COOPERATIVE`, `AUTHORITATIVE`, or `PRESET` to follow the preset. Applies from each entity's next check |

## Suits

Ad Astra's suits protect as ZAS³'s do. Wear all four pieces: see [How protection adds up](Suits-and-Internals#how-protection-adds-up).

| Suit | Seals breathing | Pressure | Temperature |
|---|---|---|---|
| Space suit | Helmet | Low, down to vacuum | 0 to 500 K |
| Netherite space suit | Helmet | All | All |
| Jet suit | Helmet | All | All |

None of them slows you down.

### Suit oxygen

The oxygen in the chest piece is a tank for [internals](Suits-and-Internals#internals) that is **always on**: you breathe it whenever the helmet is on, without pressing the internals key.

| | |
|---|---|
| Needs | A helmet that seals, and a chest piece holding oxygen. Pants and boots only add protection |
| A full store | 17.5 mol of O₂, the same as one O₂ tank, whatever the suit's size in mB |
| Output | 21.3 kPa |
| Lasts | About 8.6 hours of wearing the helmet |
| Too low to breathe from | Under 3.5 % of the store. You then breathe the air around you. With internals switched on, the next tank in your offhand or hotbar is used |

- **It's used wherever the helmet is on,** in breathable air too: about 0.2 % of the store a minute. Take the helmet off indoors to keep it.
- **Ad Astra's own drain stops** while the suit gives you air. Under water, Ad Astra still takes its own share as well.
- **The HUD's internals row** reads on while you breathe the suit. Its tank reading shows the store as a tank's pressure, 609 kPa when full.

## Mobs

Every mob in Ad Astra's `#ad_astra:lives_without_oxygen` and `#ad_astra:can_survive_in_space` tags is in [`#zas:atmosphere_immune`](Datapack-Tags#zasatmosphere_immune): pressure and temperature don't harm it. That covers Ad Astra's own mobs and the vanilla ones Ad Astra lists, such as zombies, skeletons and blazes.

## The data pack

The suit ratings and the mob tag are in a built-in data pack, **ZAS³ Ad Astra**. It's always on and sits below every other pack, so a datapack overrides any file in it:

| File | Holds |
|---|---|
| `data/zas/zas/protection/ad_astra_space_suit.json`, `ad_astra_space_helmet.json` | The space suit's [protection](Datapack-Life-Support#protection) |
| `data/zas/zas/protection/ad_astra_heavy_suits.json`, `ad_astra_heavy_helmets.json` | The netherite space suit's and the jet suit's |
| `data/zas/tags/entity_type/atmosphere_immune.json` | Ad Astra's two mob tags |

## For mod authors

The adapter uses only the [public API](API-Guide) and Ad Astra's own API package, with no mixins, so it works as a pattern for another space mod: see [Working with a space mod](API-Guide#working-with-a-space-mod).
