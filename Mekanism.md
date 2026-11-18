# Mekanism

With [Mekanism](https://modrinth.com/mod/mekanism) installed:

- Some of its chemicals [are ZAS³ gases](#which-chemicals-are-gases).
- Its tubes, tanks and machines [connect to ZAS³'s pipes](#tubes-tanks-and-pipes).
- Gas it would delete is [released into the room](#venting).
- Its [breathing gear](#breathing-gear) works in ZAS³'s atmosphere.
- Its heat blocks [warm and cool rooms](#heat).

Nothing is needed but both mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | Mekanism 10.7.15 and newer, for Minecraft 1.21.1 |
| Older Mekanism | The adapter stays off, with one warning in the log. Both mods still run |
| No Mekanism | Nothing of the adapter loads |

**Three things to take care with:**

- **Chlorine, hydrogen chloride and sulfur dioxide** harm in [tiny amounts](#toxic-gases). Vent them outdoors, or wear a gas mask.
- **An electrolytic separator set to dump** fills a sealed room with hydrogen and oxygen, a mixture that [burns](Fire#gas-fires).
- **A running Fusion Reactor** makes a sealed room deadly in 10 to 15 minutes unless the room is [cooled](#reactors).

## Amounts

Mekanism counts chemicals in mB. ZAS³ counts gas in moles.

**1 mB is 1 L of gas at 101.325 kPa and 20 °C**, about 0.0416 mol, for every chemical. So 1,000 mB fill one block at one atmosphere.

Gas turns into whole mB only, rounded down. The rest stays where it was, so nothing is made or lost.

The factor is ZAS³'s own server setting, `[units] litres_per_millibucket` in [`zas-server.toml`](Server-Configuration#units), shared with [other mods' fluid tanks](Datapack-Fluid-Gases). Before 1.2.0 it was in `zas-mekanism-server.toml`.

## Which chemicals are gases

| Chemical | Gas | Notes |
|---|---|---|
| `mekanism:oxygen` | `zas:oxygen` | |
| `mekanism:hydrogen` | `zas:hydrogen` | |
| `mekanism:water_vapor` | `zas:water_vapor` | |
| `mekanism:steam` | `zas:water_vapor` | Arrives at 100 °C or hotter. Water vapour at 100 °C or hotter leaves as steam |
| `mekanism:chlorine` | `zas:chlorine` | |
| `mekanism:hydrogen_chloride` | `zas:hydrogen_chloride` | |
| `mekanism:sulfur_dioxide` | `zas:sulfur_dioxide` | |
| `mekanism:ethene` | `zas:ethene` | |
| `mekanismgenerators:deuterium` | `zas:deuterium` | |
| `mekanismgenerators:tritium` | `zas:tritium` | |
| `mekanismgenerators:fusion_fuel` | Half `zas:deuterium`, half `zas:tritium` | One way: the gases never turn back into fuel |
| `zas:nitrogen` | `zas:nitrogen` | [Added by ZAS³](#gases-as-chemicals), as are the four below |
| `zas:carbon_dioxide` | `zas:carbon_dioxide` | |
| `zas:nitrous_oxide` | `zas:nitrous_oxide` | |
| `zas:carbon_monoxide` | `zas:carbon_monoxide` | |
| `zas:methane` | `zas:methane` | |

Every other chemical stays in Mekanism: liquids such as brine and sulfuric acid, metals, radioactive chemicals, infuse types, pigments and slurries. A [datapack](#datapack-the-chemical-map) can add more.

Mekanism's fluids are not gases either. Its liquid oxygen, liquid hydrogen and the other liquefied gases are in `#zas_atmos:never_gas`, so they stay out of pipes even though they carry the gases' `c:` tags. A Mekanism block with both a chemical tank and a fluid tank joins a pipe through its chemicals only. See [Fluid gases](Datapack-Fluid-Gases).

## Tubes, tanks and pipes

Mekanism's pressurized tubes, tanks and machines connect straight to ZAS³'s pipes. No block goes between: put one against the other and they join.

| Side by side | What happens |
|---|---|
| A pressurized tube and a pipe part | The tube connects and the pipe grows an arm to it. What the tube carries goes into the pipe. To take gas out of the pipe, sneak-use a Configurator on that side of the tube until it reads **Pull** |
| A tank or machine that ejects, facing a pipe part | It pushes its chemical into the pipe, at its own rate |
| A pipe and any side of a tank or machine that has a chemical tank | The pipe grows an arm to it. Each atmos tick the pipe and the tank share gas until they are level |

A chemical becomes gas, and gas a chemical, the moment it crosses, at [1 mB to 1 L](#amounts). Only chemicals that [are gases](#which-chemicals-are-gases) cross. Anything else stays in Mekanism: a tube holding sulfuric acid stays full, and a pipe beside a tank of it moves nothing.

### Parts a tube connects to

A tube connects wherever a [pipe](Pipe) would:

- Any face of a pipe.
- The face a [pipe end cap](Pipe-End-Cap) points at.
- The bottom of a [connector port](Connector-Port).
- The underside of a [large gas tank](Large-Gas-Tank).
- The pipe faces of a [manual valve](Manual-Valve), [redstone valve](Redstone-Valve), [pressure pump](Pressure-Pump), [volume pump](Volume-Pump), [filter](Filter), [mixer](Mixer), [vent](Vent), [scrubber](Scrubber), [passive vent](Passive-Vent), [heat exchanger](Heat-Exchanger), [radiator adaptor](Radiator-Adaptor) and [water electrolyzer](Water-Electrolyzer).

Not a [canister](Canister) or [radiator pipe](Radiator-Pipe): put a pipe or a connector port between.

### What crosses

- **Into a pipe: any chemical that is a gas,** whatever the pipe already holds, up to 4,500 kPa, a pump's highest pressure. A tube or an ejecting tank fills a pipe that far with no power.
- **Out of a pipe: only a nearly pure gas.** A Mekanism tank holds one chemical and a pipe holds a mixture. Gas leaves a pipe only while one gas is at least **99 %** of it. Then that gas alone leaves, and only as much as keeps what stays at 99 %. To get one gas out of a mixture, use a [filter](Filter) first.

  | The pipe holds | What leaves |
  |---|---|
  | Oxygen | All of it |
  | Air | Nothing |
  | 99.5 % oxygen, 0.5 % nitrogen | About half the oxygen. What stays is 99 % oxygen |

  The share is a [setting](#settings); at 0 each gas leaves on its own.
- **Whole mB.** Gas crosses in whole mB, rounded down. The rest stays where it was.
- **Temperature is lost.** A chemical has no temperature. Gas comes out of Mekanism at 20 °C, steam at 100 °C, however hot it went in.

### Tanks and machines

- **A tank's size is a volume.** At 1 mB to 1 L a Basic chemical tank is 64,000 L, and a full one is at one atmosphere. A pipe above the tank's pressure fills it. A pipe below it draws from it.
- **Sides are Mekanism's.** A pipe fills a tank only through a side set to input, and draws only from a side set to output. A newly placed chemical tank gives at its front and takes on its other five sides.
- **Ejecting** tanks and machines push into the pipe as well, up to 4,500 kPa. Turn auto-eject off in the side configuration to have the pipe draw only down to level.
- A pipe joins every side that has a chemical tank, as a tube does, even one no gas can go into. Nothing moves there, and the pipe's end is closed.
- **An [analyzer](Atmos-Analyzer) used on a tank reads the tank,** on any side: a full one at 101.3 kPa, a half-full one at 50.7. A tank of a chemical that isn't a gas, and a tube, read the air in front of them.

### Radioactive chemicals

No radioactive chemical is a gas. If a [datapack](#datapack-the-chemical-map) maps one, it becomes its gas as it enters a pipe and its radiation is released once, by Mekanism, where it crossed. The gas carries none, and never turns back into that chemical.

## Gases as chemicals

Mekanism has no chemical for five of ZAS³'s gases, so the adapter adds them. They exist only while Mekanism is installed, and show in Mekanism's tanks, tubes and screens under the gas's own name.

| Chemical | Gas | Colour |
|---|---|---|
| `zas:nitrogen` | Nitrogen | Red |
| `zas:carbon_dioxide` | Carbon dioxide | Grey |
| `zas:nitrous_oxide` | Nitrous oxide | Pink |
| `zas:carbon_monoxide` | Carbon monoxide | Purple |
| `zas:methane` | Methane | Brown |

With these, every gas ZAS³ ships can be moved and stored by Mekanism. No Mekanism recipe uses them.

A gas a [datapack adds](Datapack-Gases) gets no chemical of its own: map it onto an existing chemical with the [chemical map](#datapack-the-chemical-map), or it stays out of Mekanism. The server log lists such gases when it starts.

## Venting

Where Mekanism deletes a chemical that [is a gas](#which-chemicals-are-gases), ZAS³ releases it into the room instead. Any other chemical is deleted as before.

| Mekanism deletes | The gas leaves |
|---|---|
| A chemical tank set to Dumping or Dumping Excess | At the tank |
| An electrolytic separator's output set to Dumping or Dumping Excess | At the separator |
| An industrial turbine set to Dumping or Dumping Excess | Outside a turbine vent, a different vent each tick |
| A dump button: the factories with a chemical tank, the metallurgic infuser | At the machine |
| A gauge dropper emptying a tank: sneak-click on the gauge | At the machine. For a multiblock, outside the block whose window is open |
| A gauge dropper emptied in the hand: sneak-use | At the player's head |
| A broken pressurized tube: what the tubes left can't hold | Where the tube was |

- **Amounts** are as [above](#amounts): 1 mB is 1 L of gas, so a full Basic chemical tank is 64 blocks of air.
- **Temperature.** The gas arrives at the room's temperature; steam at 100 °C or hotter.
- **At the machine** means its own block if its shape leaves a gap around it, as a chemical tank's does. For a machine that is a full block, it's the nearest block beside it that holds air: below first, then above, north, south, west, east.
- **Outdoors** the gas is lost to the open air.
- **Walled in on every side**, a full-block machine loses the gas, as before. Any other machine fills the small gap around itself, where the pressure climbs fast. Leave it an open side.
- **Still deleted:** the steam a turbine uses, a machine destroyed with chemicals in it, a reactor meltdown.

**Chlorine, hydrogen chloride and sulfur dioxide are dangerous to let into a room.** They [harm in tiny amounts](#toxic-gases):

| Gas | Harms from | In a sealed 3 × 3 × 3 room, that is |
|---|---|---|
| Chlorine | 0.001 kPa | 0.27 mB |
| Hydrogen chloride | 0.005 kPa | 1.3 mB |
| Sulfur dioxide | 0.01 kPa | 2.7 mB |

A tank set to Dumping sheds thousands of mB a second. Vent these outdoors, or wear a gas mask.

**An electrolytic separator set to dump fills a sealed room with hydrogen, oxygen or both.** Hydrogen [burns](Fire#gas-fires) from 4 % of the air.

### Venting on purpose

To vent on purpose, put a [passive vent](Passive-Vent) on the tube or against the machine's output: its pipe face to the pressurized tube, or to the side of a tank or machine that ejects. The chemical becomes gas [as it crosses](#tubes-tanks-and-pipes), and the vent lets it into the room in front of its grille.

| | |
|---|---|
| Takes | Chemicals that [are gases](#which-chemicals-are-gases). Anything else stays in the tube or machine |
| Rate | About 2,800 mB a second for each vent, less as the room fills |
| A full Basic chemical tank | Empty after 16 s; in the room after about a minute |
| Stays in the vent | Its own 400 L, at the room's pressure |

- **Why that rate.** A chemical enters the vent up to 4,500 kPa, and each second the vent lets out 16.3 % of what it holds over the room's pressure. For more, put several vents on the tube, or pipe between the tube and the vent.
- **While a tank pushes,** the vent is at 4,500 kPa and the tube stays part full. A [wrench](Wrench) won't take the vent off until it has let the gas out.
- **Two ways.** A passive vent also lets the room's gas in. Air goes no further, since [only a nearly pure gas](#what-crosses) leaves for Mekanism.
- **The cap and the [venting settings](#settings) don't apply.** They are for what Mekanism deletes.
- With the [content switched off](Server-Configuration#zas_atmos-startuptoml) there is no passive vent.

### The cap

Each source releases at most **20,000 mB a second**: 20 blocks of air. A source is one machine, one multiblock, one broken tube, or one player with a dropper. Above the cap, the rest is deleted, as Mekanism does without ZAS³.

An Ultimate chemical tank set to Dumping sheds 409,600 mB a second. Uncapped, that adds a whole atmosphere of pressure to a 7 × 7 × 8 room every second.

### Vented radioactive chemicals

No radioactive chemical is a gas, so Mekanism deletes and radiates them as before. If a [datapack](#datapack-the-chemical-map) maps one, it's released as its gas and its radiation is applied once, by Mekanism, where it left:

- A gauge dropper emptying a tank and a broken tube: Mekanism radiates all of it, as before, whatever the cap lets out as gas.
- Everywhere else: for the amount released.
- Into a passive vent: at the vent, as it crosses.

## Gases the adapter adds

Six gases exist only while Mekanism is installed. None is visible.

| Gas | Formula | Molar mass (kg/mol) | C_v (J/(mol·K)) | Tags |
|---|---|---|---|---|
| `zas:chlorine` | Cl₂ | 0.070900 | 25.63 | toxic |
| `zas:hydrogen_chloride` | HCl | 0.036458 | 20.82 | toxic |
| `zas:sulfur_dioxide` | SO₂ | 0.064058 | 31.56 | toxic |
| `zas:ethene` | C₂H₄ | 0.028054 | 34.57 | |
| `zas:deuterium` | D₂ | 0.004028 | 20.88 | |
| `zas:tritium` | T₂ | 0.006032 | 20.79 | |

In the analyzer, the other windows, JEI, EMI and AE2 each has the colour of its Mekanism chemical.

Gas masks filter the toxic ones, and scrubbers remove them. They harm: see [Toxic gases](#toxic-gases).

If Mekanism is removed, worlds holding these gases still load; the gas is dropped as for any [removed gas](Datapack-Gases).

Chlorine, sulfur dioxide, ethene, deuterium and tritium are [NuclearCraft](NuclearCraft#gases)'s too. Either mod brings them, and with both they are defined once. Other mods' fluids in `#c:chlorine`, `#c:sulfur_dioxide`, `#c:ethene`, `#c:deuterium` and `#c:tritium` are these gases in a pipe: see [Fluid gases](Datapack-Fluid-Gases).

## Toxic gases

Three of the added gases harm, measured as partial pressure in the breath.

| Gas | At | Effect |
|---|---|---|
| Chlorine | 0.0001 kPa | HUD warning |
| Chlorine | 0.001 kPa | Nausea, Weakness, 0.5 HP/s |
| Chlorine | 0.01 kPa | Unconscious, 2 HP/s |
| Hydrogen chloride | 0.0005 kPa | HUD warning |
| Hydrogen chloride | 0.005 kPa | Nausea, Weakness, 0.5 HP/s |
| Hydrogen chloride | 0.05 kPa | Unconscious, 2 HP/s |
| Sulfur dioxide | 0.0005 kPa | HUD warning |
| Sulfur dioxide | 0.01 kPa | Nausea, Weakness, 0.5 HP/s |
| Sulfur dioxide | 0.1 kPa | Unconscious, 2 HP/s |

These are tiny amounts: 1 mB of chlorine let into a sealed 27-block room is 0.004 kPa. A [gas mask](Masks), running scuba gear or an Inhalation Purification Unit keeps all three out. The numbers are [hazard profiles](Datapack-Life-Support#hazard-profiles) in the built-in datapack, so a datapack can change them.

A room keeps a harmful trace. Opening a wall vents it over minutes, not at once, and it spreads through open doors to the rooms next door: see [Zones and pressure](Zones-and-Pressure#changes).

## Breathing gear

| Gear | Breathing | Pressure | Temperature | Notes |
|---|---|---|---|---|
| Scuba Mask and Scuba Tank | From the tank, anywhere | No | No | The tank must be switched on and hold oxygen. Filters toxic gases |
| MekaSuit | Helmet seals | All | All | Each piece covers its [share](Suits-and-Internals#how-protection-adds-up): all four for full protection |
| Inhalation Purification Unit | | | | Filters toxic gases while the helmet has energy. No oxygen |
| Electrolytic Breathing Unit | | | | As in Mekanism: air from water or rain only, so none in a vacuum |

### Scuba gear

- **Its own switch.** Switch the tank on with Mekanism's Chest Mode Switch key. The ZAS³ internals key isn't needed, and switching internals off doesn't stop it.
- **It runs** while you wear both pieces, the tank is on and it holds oxygen. Then you breathe the tank's oxygen whatever the air is, under water too.
- **The tank loses 1 mB a tick** while it runs, as in Mekanism: a full tank of Mekanism's default size lasts 20 minutes. ZAS³ takes nothing more.
- **The [HUD](HUD-and-Sounds) shows** while it runs, with the internals row on. The tank reading stays at 101 kPa: Mekanism's own display shows how full the tank is.
- **No suit.** It doesn't protect against vacuum, pressure, heat or cold. A [server setting](#settings) makes it protect against all of them.
- An empty or switched-off tank gives nothing: you breathe the room.

### MekaSuit

- The four pieces together protect against every pressure and temperature, charged or not.
- The helmet seals your breathing but supplies nothing. In a vacuum, carry a [gas tank](Gas-Tanks) and switch [internals](Suits-and-Internals#internals) on.
- The **Inhalation Purification Unit** filters CO, N₂O, chlorine, hydrogen chloride and sulfur dioxide out of your breath while it is enabled and the helmet has energy. It also absorbs toxic gas damage, for energy, as it absorbs magic damage. That includes damage from CO₂, which it doesn't filter.
- The **Electrolytic Breathing Unit** works only in water or rain, as in Mekanism.

### Damage

| ZAS³ damage | MekaSuit | Scuba gear running |
|---|---|---|
| Hypoxia | Not absorbed | Not prevented |
| Toxic gas | Absorbed only by the Inhalation Purification Unit | Prevented |
| Decompression, barotrauma, frostbite, burns | Not absorbed: the suit's protection above already counts | Not prevented |
| Airflow impact | Absorbed, as flying into a wall is | Not prevented |

The Robit isn't harmed by pressure or temperature.

### Changing it with a datapack

The MekaSuit's protection is [protection data](Datapack-Life-Support#protection), `data/mekanism/zas/protection/mekasuit.json`, in the built-in datapack. Scuba gear and the purification unit are code: they give the player sealed breathing, filtering and a supply only while they work.

Mekanism's own data decides what its gear does to ZAS³'s damage: the adapter adds `zas:toxic_gas` to the damage type tag `mekanism:is_preventable_magic` and `zas:airflow_impact` to the data map `mekanism:mekasuit_absorption`.

## Heat

Mekanism's heat blocks exchange heat with the room they stand in. A Resistive Heater or a Fuelwood Heater warms a sealed room, and so does a hot boiler. A block colder than the room cools it.

- **Which blocks:** every block that exposes Mekanism's heat capability. In Mekanism those are the Resistive Heater, the Fuelwood Heater, the Heat Generator, Thermodynamic Conductors, the Quantum Entangloporter, the Thermoelectric Boiler's casing, the Thermal Evaporation Plant's valves, and the Fission and Fusion Reactor ports. Another mod's block that exposes the same capability counts too.
- **Which sides:** each side that faces a position holding a zone's gas, and on which the block exposes heat. A side against a full block exchanges nothing. A Thermodynamic Conductor exposes heat only on the sides it connects on.
- **How fast:** each such face conducts 10 W/K, less through a block's own insulation as Mekanism counts it. A heater's face passes about 9.3 W/K, a Basic Thermodynamic Conductor's about 1.2 W/K, and an Ultimate one's next to nothing.
- **No more than 50 kW a block or multiblock:** one heat block, or one whole multiblock with all its faces and ports, passes at most 50,000 W to and from the rooms it touches. Only the hottest and the largest reach that: a running Fusion Reactor, a large hot boiler, a Fission Reactor with many ports near meltdown.
- **Nothing is made or lost:** the room gains exactly what the block loses, and neither passes the other's temperature.
- **A multiblock is one body:** its heat counts once, and every face that exposes heat conducts.
- **Not in the open air, in a near vacuum or in a paused zone.** There only Mekanism's own loss applies.

A Resistive Heater at its default 100 J/t turns 60 J/t into heat, which is 1,200 W. Standing on the floor of a room it settles about 25 K above the room and gives it about 1,170 W.

Mekanism still loses heat of its own to the biome's temperature, as it does without ZAS³. That heat isn't added to the room. For a heater standing in a room it is about a fortieth of what the room gets.

### Mekanism's own loss, to the room

A server can turn `[heat] ambient_from_rooms` on. It is off by default.

- **Which blocks:** a heat block that is no part of a multiblock: the Resistive Heater, the Fuelwood Heater, the Heat Generator, Thermodynamic Conductors and the Quantum Entangloporter.
- **A side that faces a room** loses its heat to the room's temperature, not the biome's, and the room gains that heat. A block colder than its room gains from it what the room gives up.
- **A side that faces the open air** loses to the outside temperature as ZAS³ has it, which on another planet isn't what the biome says.
- **What keeps Mekanism's own:** multiblocks and their ports (boilers, evaporation plants, both reactors), a side against a block, a side in a vacuum, and the heat between two heat blocks that stand next to each other.
- **The 50 kW ceiling** counts this heat too.
- The Heat Generator still makes power by the biome's temperature.

### Reactors

A reactor's ports are heat blocks, so a reactor in a sealed, pressurised room warms it.

- **A Fusion Reactor** runs at tens of millions of kelvin and more, and gives its room the full 50 kW whenever it runs. A sealed stone room built tightly round one passes 360 K, where an unprotected player starts to burn, after about 10 to 15 minutes, and sooner if the room is cut out of rock (6 to 13 minutes). It keeps rising after that.
- **Keeping it cool:** two or three [air conditioners](Air-Conditioner) hold a stone-walled room with open air outside under 360 K, and six to eight a room in rock. Ten carry all of the heat off. Walls of glass or metal to the open air lose far more heat than stone. A room that isn't sealed isn't warmed at all.
- **A Fission Reactor** is far cooler. With four ports it gives its room about 12 kW at 600 K, which warms a stone room by some 20 K. Near 1,200 K, where Mekanism starts to damage it, it gives about 35 kW.

## Settings

`zas-mekanism-server.toml`, a [server config](Server-Configuration): `config/`, or `<world>/serverconfig/` for one world. The file exists only with Mekanism installed. Changes need no restart.

| Key | Default | Meaning |
|---|---|---|
| `[connection] min_purity` | `0.99` | The least share, 0 to 1, that one gas must be of a pipe's contents for that gas to leave into a tube, tank or machine. Only as much leaves as keeps what stays at this share. `0`: each gas leaves on its own |
| `[gear] scuba_protects` | `false` | `true`: a Scuba Mask and Scuba Tank worn together protect against every pressure and temperature, switched on or not |
| `[venting] enabled` | `true` | Release what Mekanism deletes as gas. `false`: Mekanism deletes it, as without ZAS³ |
| `[venting] max_millibuckets_per_second` | `20000` | The most one source releases in a second, in mB. 0 or more |
| `[venting] release_above_cap` | `false` | `true`: release what is above the cap too, so nothing is deleted |
| `[heat] face_conductance` | `10.0` | What one face of a heat block conducts to a zone's gas, in W/K, 0 to 10,000. `0` turns the exchange off |
| `[heat] joules_per_heat_unit` | `1.0` | How many joules one unit of Mekanism's heat is, 0.001 to 1,000 |
| `[heat] max_body_watts` | `50000.0` | The most heat one heat block, or one whole multiblock, passes to and from the zones it touches, in W. `0`: no ceiling |
| `[heat] ambient_from_rooms` | `false` | `true`: a heat block that is no part of a multiblock loses [Mekanism's own heat loss](#mekanisms-own-loss-to-the-room) to the room or the open air round it, where Mekanism uses the biome's temperature. A room gains that heat |

## Datapack: the chemical map

Each file maps one chemical:

```
data/<namespace>/zas/mekanism_chemical/<path>.json   →   chemical <namespace>:<path>
```

```json
{ "gas": "zas:water_vapor", "min_temperature": 373.15 }
```

```json
{ "gases": { "zas:deuterium": 0.5, "zas:tritium": 0.5 } }
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `gas` | string | this or `gases` | The gas the chemical is |
| `gases` | object | this or `gas` | For a chemical that is several gases: each gas's mole fraction, adding up to 1. Always one way |
| `min_temperature` | number | no | K. The gas arrives at least this hot. Where several chemicals are one gas, the gas leaves as the one with the highest `min_temperature` it has reached |
| `one_way` | boolean | no | `true`: the gas never turns back into this chemical |

- **A chemical with no file never becomes gas.** To add one, add a file. To remove a shipped one, ship a file of the same name holding only a failed condition: `{"neoforge:conditions": [{"type": "neoforge:false"}]}`.
- **Loads** when the server starts and on `/reload`.
- **Another mod's chemicals** can be mapped: a file for a chemical that isn't registered is ignored.
- **A radioactive chemical** can be mapped. It [radiates once](#radioactive-chemicals) as it becomes gas, and its gas never turns back into it, whatever `one_way` says.
- A file naming a gas the server doesn't define is ignored with a warning. An invalid file is skipped with an error naming the file and the field.
- If two chemicals are the same gas at the same `min_temperature`, the gas leaves as the one whose id sorts first, with a warning. Mark the others `"one_way": true`.

The shipped map and gases are a built-in datapack, **ZAS³ Mekanism**. It's always on and sits below every other pack, so any datapack overrides it.
