# NuclearCraft

With [NuclearCraft: Neoteric](https://modrinth.com/mod/nuclearcraft-neoteric) installed:

- Its gases [are ZAS³ gases](#gases), in its tanks and in ZAS³'s pipes. The toxic ones [harm](#toxic-gases), and a gas mask filters them.
- Its steams [are water vapour](#steam) at their own temperatures.
- A fission reactor's heat [warms the room](#reactor-heat) it stands in.
- The HEV suit [is a suit](#hev-suit).
- With [Nuclear Radiation](#nuclear-radiation), ZAS³'s masks keep its radioactive gas out.

Nothing is needed but the mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | NuclearCraft: Neoteric 1.3.2 and newer, for Minecraft 1.21.1 |
| Older NuclearCraft | The adapter stays off, with one warning in the log. Both mods still run |
| No NuclearCraft | Nothing of the adapter loads |

## Gases

Thirteen gases exist only while NuclearCraft is installed. None is visible.

| Gas | Formula | Molar mass (kg/mol) | C_v (J/(mol·K)) | Tags |
|---|---|---|---|---|
| `zas:argon` | Ar | 0.039950 | 12.47 | |
| `zas:neon` | Ne | 0.020180 | 12.47 | |
| `zas:helium` | He | 0.0040026 | 12.47 | |
| `zas:helium_3` | ³He | 0.0030160 | 12.47 | |
| `zas:radon` | Rn | 0.222018 | 12.47 | |
| `zas:nitric_oxide` | NO | 0.030006 | 21.53 | toxic |
| `zas:nitrogen_dioxide` | NO₂ | 0.046005 | 28.66 | toxic |
| `zas:fluorine` | F₂ | 0.037996 | 22.99 | toxic |
| `zas:ammonia` | NH₃ | 0.017031 | 27.34 | toxic |
| `zas:fluoromethane` | CH₃F | 0.034033 | 29.19 | |
| `zas:oxygen_difluoride` | OF₂ | 0.053995 | 34.99 | toxic |
| `zas:diborane` | B₂H₆ | 0.027668 | 49.79 | toxic |
| `zas:sulfur_trioxide` | SO₃ | 0.080057 | 42.35 | toxic |

Five more it shares with Mekanism: chlorine, sulfur dioxide, ethene, deuterium and tritium, as on the [Mekanism](Mekanism#gases-the-adapter-adds) page. Argon, helium and helium-3 come with [Modern Industrialization](Modern-Industrialization) too. With both mods they are defined once.

Molar masses are CIAAW 2024 standard atomic weights; helium-3's and radon-222's are their atomic masses. Heat capacities are C_p at 298.15 K from the NIST-JANAF tables, less R. Each file cites its sources.

In the analyzer, the other windows, JEI, EMI and AE2 each has the colour of its NuclearCraft fluid.

If NuclearCraft is removed, worlds holding these gases still load; the gas is dropped as for any [removed gas](Datapack-Gases).

### In tanks and pipes

Each gas fluid of NuclearCraft's is the ZAS³ gas of its name, by its `c:` fluid tag: a NuclearCraft tank of argon joins a ZAS³ pipe, and a pipe of argon fills NuclearCraft's fluid pipes. Amounts are as for any mod's [fluid gases](Datapack-Fluid-Gases#amounts): 1 mB is 1 L at one atmosphere.

Not mapped: hydrogen chloride, a liquid in NuclearCraft; quantite energy and carbon, which aren't gases.

### Steam

| NuclearCraft fluid | Gas | Arrives at | Back into a tank as it |
|---|---|---|---|
| Steam | Water vapour | 100 °C | At 100 °C and hotter |
| High-pressure steam | Water vapour | Its own 110 °C | Never: it leaves as steam |
| Exhaust steam | Water vapour | Its own 19 °C | Never |
| Low-pressure steam, low-quality steam | Water vapour | Their own −1 °C | Never |
| Hot helium | Helium | Its own 420 °C | At 420 °C and hotter |

The spent steams arrive as cold as NuclearCraft has them. To leave as steam again, their vapour has to be heated to 100 °C first.

## Toxic gases

Seven of the added gases harm, measured as partial pressure in the breath.

| Gas | HUD warning | Nausea, Weakness, 0.5 HP/s | Unconscious, 2 HP/s |
|---|---|---|---|
| Nitric oxide | 0.0025 kPa | 0.01 kPa | 0.1 kPa |
| Nitrogen dioxide | 0.0005 kPa | 0.0013 kPa | 0.013 kPa |
| Fluorine | 0.00001 kPa | 0.0025 kPa | 0.025 kPa |
| Ammonia | 0.005 kPa | 0.03 kPa | 0.3 kPa |
| Oxygen difluoride | 0.000005 kPa | 0.00005 kPa | 0.0005 kPa |
| Diborane | 0.00001 kPa | 0.0015 kPa | 0.015 kPa |
| Sulfur trioxide | 0.000025 kPa | 0.00037 kPa | 0.0037 kPa |

The warning is at the US workplace exposure limit, the first effects at the level NIOSH calls immediately dangerous, and unconsciousness at ten times that. Sulfur trioxide turns to sulfuric acid mist in the lungs and is rated as that.

A [gas mask](Masks) filters them all, and a [scrubber](Scrubber) removes them. The numbers are [hazard profiles](Datapack-Life-Support#hazard-profiles) in the built-in datapack, so a datapack can change them.

Fluorine, oxygen difluoride, diborane and ammonia don't burn or feed fire in ZAS³: there are no [reactions](Datapack-Fire-and-Reactions) for them.

## Reactor heat

A formed fission reactor warms the room round it by what its heat sinks remove. NuclearCraft deletes that heat; with ZAS³ it goes into the air beside the reactor's casing.

- **How much:** what NuclearCraft's sinks remove each tick: all they can while the reactor holds heat, otherwise what the fuel makes. An idle reactor gives nothing, and neither does one too far from players for its chunk to run.
- **1 unit of NuclearCraft's heat is 1 J.** A reactor making 50 H a tick heats its room by 1 kW. The most one reactor gives is 50 kW. Both are [settings](#settings).
- **Where:** the rooms beside the casing's outer faces, shared by how many faces each touches. A face in the open air gives its share to the open air. A face against a full block or a near vacuum gives nothing, and the others share it.
- **Energy or steam:** either way. A reactor in steam mode warms the room too.

A reactor in a sealed room heats it until the room is cooled: an [air conditioner](Air-Conditioner), a [radiator pipe](Radiator-Pipe) or vents to a cold room. 1 kW warms a 125-block room of air by about half a kelvin a minute.

## HEV suit

The four pieces are rated as the MekaSuit is:

| Pressure | Temperature | Breathing |
|---|---|---|
| All | All | The helmet seals |

- Each piece covers its [share](Suits-and-Internals#how-protection-adds-up): all four for full protection.
- Charged or not.
- The helmet seals your breathing. Air comes from a tank: a [gas tank](Gas-Tanks) and [internals](Suits-and-Internals#internals).

The rating is [protection data](Datapack-Life-Support#protection) in the built-in datapack: `data/nuclearcraft/zas/protection/hev.json`.

## Nuclear Radiation

NuclearCraft needs [Nuclear Radiation](https://modrinth.com/mod/nuclear-radiation). With ZAS³ Atmospherics on, a [breath mask, gas mask](Masks) or [hardsuit](Hardsuit) helmet in the head slot keeps Nuclear Radiation's radioactive gas out of your breath. They give no shielding from radiation.

- Only in the armour head slot: Nuclear Radiation doesn't look in [Curios or Accessories](Curios-and-Accessories) slots.
- The data is Nuclear Radiation's own format, in ZAS³ Atmospherics' built-in datapack: `data/zas_atmos/nuclear_radiation/armor_protection/`.

## Settings

`zas-nuclearcraft-server.toml`, a [server config](Server-Configuration): `config/`, or `<world>/serverconfig/` for one world. The file exists only with NuclearCraft installed. Changes need no restart.

| Key | Default | Meaning |
|---|---|---|
| `[heat] joules_per_heat_unit` | `1.0` | How many joules one unit of NuclearCraft's reactor heat is, 0 to 1,000,000. `0` turns the reactor heat off |
| `[heat] max_watts` | `50000.0` | The most one reactor gives its rooms, in W, 0 to 10¹². `0` is no limit |
