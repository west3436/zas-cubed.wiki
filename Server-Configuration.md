# Server configuration

ZAS³'s config files are split by who owns each setting. Data that pack makers tune, such as gases and each dimension's air, lives in [datapacks](Datapacks) instead.

| File | Owner | Holds |
|---|---|---|
| `zas-server.toml` | The server operator | Simulation tuning, hazards, admin settings |
| `ss13_framework-presets.toml` | The server operator | The [preset](Presets) and its overrides, for every mod built on SS13 Framework. Written by `/zas preset`; see [The preset file](Presets#the-preset-file) |
| `zas_atmos-server.toml` | The server operator | Device power, controllers, container failure, suits, radiators |
| `zas-mekanism-server.toml` | The server operator | The [Mekanism](Mekanism#settings) adapter. Only there with Mekanism installed |
| `zas-adastra-server.toml` | The server operator | The [Ad Astra](Ad-Astra#oxygen-distributors) adapter's mode. Only there with Ad Astra installed |
| `zas-ae2-server.toml` | The server operator | The [Applied Energistics 2](Applied-Energistics-2#settings) adapter. Only there with AE2 installed |
| `zas-aeronautics-server.toml` | The server operator | The [Create Aeronautics](Create-Aeronautics#settings) adapter. Only there with Aeronautics installed |
| `zas-nuclearcraft-server.toml` | The server operator | The [NuclearCraft](NuclearCraft#settings) adapter's reactor heat. Only there with NuclearCraft installed |
| `zas_atmos-startup.toml` | The installation, the same on the server and every client | Whether ZAS³ Atmospherics loads at all: see [below](#zas_atmos-startuptoml) |
| `zas-common.toml`, `zas-client.toml` | The installation and each player | Threads, display units: see [Client configuration](Client-Configuration) |

**Server configs are per world.** NeoForge reads `<world>/serverconfig/<file>` if the world has one, and `config/<file>` otherwise. A dedicated server has no client config.

## When changes apply

NeoForge reloads a config file when it changes on disk, so edits need no restart. Every server setting is live unless marked **Restart-only**:

| Settings | Apply from |
|---|---|
| `excluded_dimensions` | The next lookup; for the simulation, its next atmos tick |
| `ss13_framework-presets.toml` | Within a second, then the next lookup; for the simulation, its next atmos tick |
| `[atmos]`, except `single_threaded` | The next atmos tick |
| `[heat]` | The next atmos tick |
| `[units]` | The next time gas crosses to or from another mod |
| `[breathing]`, `[hazards]`, `[protection]` | Each entity's next check, at most `check_interval_ticks` away |
| `[airflow]` | The next game tick. Which blocks break, the next atmos tick |
| `[fire]` | The next check; for gas fires, the next atmos tick |
| `[commands]`, `[profiling]` | At once. A client updates its command suggestions only when it rejoins or its op status changes |
| `zas_atmos-server.toml` | Each device's next step, or the next explosion. Hardsuit slowdown within a second |
| `zas-mekanism-server.toml` | The next time each setting is used |
| `zas-adastra-server.toml` | Each entity's next check |
| `zas-ae2-server.toml` | The next gas to leave ME storage |
| `zas-nuclearcraft-server.toml` | The next atmos tick |

**Restart-only** settings keep the value they had at startup: `[atmos] single_threaded` and the common config's `worker_threads`. In singleplayer, leaving and reloading the world counts as a restart. `zas_atmos-startup.toml` is read once when the game starts, so it needs the game itself restarted.

A value out of range takes its default when the file is read, with a warning in the log. A file that doesn't parse leaves the values as they were until it does.

## `zas-server.toml`

### General

| Key | Default | Meaning |
|---|---|---|
| `excluded_dimensions` | `[]` | Dimension ids with no simulation, in addition to those a datapack excludes. Their open air still applies to hazards |
| `preset`, `[preset_options] <option>` | `NORMAL`, `"preset"` | Moved to `ss13_framework-presets.toml`. A value ZAS³ 1.2.0 left here is carried over once: see [Worlds from 1.2.0](Presets#worlds-from-120) |

### `[atmos]`: the simulation

| Key | Default | Meaning |
|---|---|---|
| `period_ticks` | `20` | Game ticks per atmos tick, 2 to 200. Rates are per second, so this changes smoothness and cost, not speed |
| `apply_delay_ticks` | `10` | Game ticks from closing a batch to applying its result, 1 to 199. Must be less than `period_ticks`; if it isn't, one less than `period_ticks` is used, with a warning in the log |
| `server_budget_ms` | `10` | Server-thread time per game tick for atmos work, in ms, 1 to 1,000 |
| `single_threaded` | `false` | **Restart-only.** Debug: run the simulation on the server thread. Results are identical |
| `conservation_checker` | `false` | Debug: run the invariant checker every atmos tick. `/zas checker` overrides it until the server stops |
| `venting` | `VOLUME_AWARE` | How room size affects venting: `VOLUME_AWARE` or `FAITHFUL`. See [Venting](#venting) |
| `delete_displaced_gas` | `false` | When a block fills a cell: `false` keeps its gas in the zone, so pressure rises; `true` deletes it, as SS13 does |
| `sealed_zone_dissolve_seconds` | `60` | How long a sealed room's air must match the open air before its zone dissolves, in seconds. Pinned zones never dissolve, nor does a room holding a gas at half its lowest [hazard threshold](Datapack-Life-Support#hazard-profiles) or more |
| `enclosure_max_cells` | `102400` | The most cells a sealed space can have and still become a zone, 1 to 102,400: by default a hall 5 × 5 chunks wide and 16 blocks high. Larger spaces count as open air. A higher limit costs more worker time when large roofed spaces or caves are checked. Zones that formed under another limit stay as they are |
| `relocation_max_cells` | `102400` | The most cells the rooms of one move by another mod can have, 0 to 16,777,216, such as a ship taking off. A larger move fails and its rooms stay where they are. See [Moving blocks with their air](API-Guide#moving-blocks-with-their-air) |
| `relocation_timeout_seconds` | `30` | How long another mod may take to complete a move, 1 to 3,600 s. After that it is cancelled and the rooms carry on where they are |

### `[heat]`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Whether zones conduct heat through walls, to and from heat sources, and radiate to a vacuum |
| `fallback_transmittance` | `1.7` | U in W/(m²·K) per block-thick layer, for blocks no datapack covers, 0.001 to 1,000,000. 1.7 is stone's |
| `wall_thickness` | `3` | How many blocks deep a wall is searched for the space beyond it, 1 to 16. Past that, heat goes to the ground at the open air's temperature |
| `near_vacuum_percent` | `1.0` | A zone thinner than this percentage of standard air's density neither conducts nor radiates |
| `emissivity` | `0.9` | The emissivity of a wall's outer face toward a vacuum, 0 to 1 |

### `[units]`

| Key | Default | Meaning |
|---|---|---|
| `litres_per_millibucket` | `1.0` | Litres of gas, at 101.325 kPa and 20 °C, in 1 mB of any other mod's gas: a [Mekanism](Mekanism#amounts) chemical or a [fluid](Datapack-Fluid-Gases#amounts). 0.001 to 1,000. Before 1.2.0 it was Mekanism's own setting |

### `[breathing]`

| Key | Default | Meaning |
|---|---|---|
| `check_interval_ticks` | `40` | Game ticks between each living entity's breath and hazard checks, 1 to 1,200. Rates are per second, so this changes smoothness and cost, not how fast anything happens |
| `max_checks_per_tick` | `100` | The most checks a server tick runs, across all dimensions, 1 to 100,000. A mob's check beyond it waits for a later tick, and counts the wait. A player's never waits |
| `oxygen_minimum_kpa` | `16.0` | The O₂ partial pressure in the breath below which the air meter drains |
| `respiration_multiplier` | `1.0` | Scales breathing inside zones: about 1 mol of O₂ per breather per hour turned into CO₂. 0 turns it off |

### `[hazards]`

| Key | Default | Meaning |
|---|---|---|
| `comfort_min_k` | `220.0` | The bottom of the comfort band. Below it, frostbite |
| `comfort_max_k` | `360.0` | The top of the comfort band. Above it, burns |
| `dimension_overrides` | `[]` | Per-dimension switches and scales, [below](#hazards) |
| `[hazards.<hazard>] enabled` | `true` | Whether the hazard harms anything |
| `[hazards.<hazard>] scale` | `1.0` | Multiplies the hazard's damage, 0 to 1,000 |

### `[airflow]`

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `true` | Whether pressure differences push entities |
| `disabled_dimensions` | `[]` | Dimensions where airflow doesn't push. Gas still flows there |
| `range_blocks` | `9.0` | How far from an opening the push reaches, 1 to 32 blocks. It falls to 0 there |
| `speed_at_1_atm` | `1.0` | The flow's speed next to an opening at a difference of 101.325 kPa, in blocks per game tick. It scales with the difference |
| `max_speed` | `1.5` | The cap on the flow's speed, in blocks per game tick |
| `response` | `0.5` | How much of the gap between an entity's speed and the flow's closes each game tick, 0 to 1 |
| `light_threshold_kpa` | `20.0` | The least difference that moves light things: items, arrows, XP orbs |
| `mob_threshold_kpa` | `65.0` | The least difference that moves players and mobs |
| `heavy_threshold_kpa` | `85.0` | The least difference that moves heavy things: minecarts, boats, armor stands |
| `max_entities_per_tick` | `256` | The most entities airflow moves per dimension per game tick. Beyond that they take turns |
| `pressure_fragile_threshold_kpa` | `150.0` | The pressure difference a fragile block such as glass holds, 0 to 100,000 kPa. It breaks above this, if the preset option `block_pressure_damage` is on |
| `pressure_fragile_breaks_per_tick` | `32` | The most fragile blocks broken per dimension per atmos tick, 1 to 4,096. The rest break in later ticks |

### `[fire]`

| Key | Default | Meaning |
|---|---|---|
| `oxygen_minimum_fraction` | `0.14` | The least O₂ mole fraction any fire needs: gas fires, vanilla fire, furnaces and campfires. A gas at or above its autoignition temperature doesn't need it |
| `oxygen_minimum_kpa` | `10.0` | The least O₂ partial pressure any fire needs, whatever the fraction |
| `incomplete_below_fraction` | `0.18` | Below this O₂ fraction, fuels burn partly to CO instead of CO₂, rising to all of it at `oxygen_minimum_fraction` |
| `spread_chance` | `0.3` | The chance per second that a gas fire spreads to each neighbouring air cell whose gas can burn |
| `block_ignition_temperature` | `573.0` | The gas temperature in K at which flammable blocks beside a zone catch fire. [Datapacks](Datapack-Fire-and-Reactions#block-ignition) lower it for wool and leaves |
| `hotspot_block_ignite_chance` | `1.0` | The chance per second that a gas fire lights a neighbouring block with vanilla ignite odds of 100. A block's own odds scale it: wool, at 30, catches at 30 % of this |

### `[protection]`

| Key | Default | Meaning |
|---|---|---|
| `head_coverage` | `0.3` | The share of the body the head slot covers |
| `chest_coverage` | `0.4` | The chest slot's share |
| `legs_coverage` | `0.2` | The legs slot's share |
| `feet_coverage` | `0.1` | The feet slot's share |

The worn pieces rated for the conditions add up their shares to a coverage *c*. Then (1 − *c*⁵) of the pressure difference from 1 atm, and (1 − *c*) of temperature damage, still reach the wearer. See [Suits and internals](Suits-and-Internals).

### `[commands]` and `[profiling]`

| Key | Default | Meaning |
|---|---|---|
| `[commands] permission_level` | `2` | The permission level every `/zas` command needs, 0 to 4 |
| `[profiling] log_interval_seconds` | `0` | Seconds between profiling reports in the server log. 0 is off |

### Hazards

Each hazard has its own `[hazards.<hazard>]` table with `enabled` and `scale`: `hypoxia`, `toxic_gas`, `decompression`, `barotrauma`, `frostbite`, `burns` and `airflow_impact`.

- **Off,** a hazard harms nothing. With `hypoxia` off the air meter doesn't drain. With `toxic_gas` off, toxic gases apply neither effects nor damage.
- **The scale** multiplies damage only, not effects or the air meter.

`dimension_overrides` changes a hazard in one dimension. Each entry is `"<dimension> <hazard> <setting>"`, where the setting is `on`, `off` or a scale. An entry that doesn't parse is dropped. `/zas hazards` shows what applies where you are.

```toml
[hazards]
# Halve burns in the Nether, and turn frostbite off in the End.
dimension_overrides = ["minecraft:the_nether burns 0.5", "minecraft:the_end frostbite off"]

[hazards.decompression]
enabled = true
scale = 1.0
```

### Venting

`[atmos] venting` picks how room size affects the flow through an opening. It's a plain option, not part of the preset.

| | `VOLUME_AWARE` (default) | `FAITHFUL` |
|---|---|---|
| Idea | Big rooms drain proportionally slower than small ones | Every room loses about the same share per second, as in SS13 |
| 27-cell room, one opening to vacuum | 2.1 % of its air per second | 8.7 % per second |
| 1,000-cell room, one opening to vacuum | 0.065 % per second | 8.2 % per second |
| Two rooms joined by one opening | Two 27-cell rooms halve their difference in about 18 s | About 4 s, whatever their size |

## `zas_atmos-server.toml`

The device mod's own server config, per world like the other. Its power values are starting points. Every key is live.

### `[power]`

All draws are in FE per tick, 0 to 100,000. See [Power](Power) for who pays for what.

| Key | Default | Meaning |
|---|---|---|
| `vent` | `10` | A [vent](Vent) while it runs |
| `scrubber` | `15` | A [scrubber](Scrubber) while it scrubs or siphons |
| `scrubber_panic` | `30` | A scrubber in panic |
| `pressure_pump` | `20` | A [pressure pump](Pressure-Pump) while it's on |
| `volume_pump` | `20` | A [volume pump](Volume-Pump) while it's on |
| `filter` | `20` | A [filter](Filter) while it's on |
| `mixer` | `20` | A [mixer](Mixer) while it's on |
| `electrolyzer` | `80` | A [water electrolyzer](Water-Electrolyzer) while it's on |
| `igniter` | `20` | An [igniter](Igniter) while it has a redstone signal |
| `fire_alarm` | `1` | A [fire alarm](Fire-Alarm), from the controller that covers it |
| `airlock_controller` | `1` | An [airlock controller](Airlock-Controller) itself. The vents linked to it add their own draws |
| `area_air_controller` | `5` | The [area air controller](Area-Air-Controller) itself, paid before anything else |
| `area_air_controller_buffer` | `10000` | The area air controller's store, in FE, 1,000 to 1,000,000. It holds more while its devices and thermostat need more than this in a second |
| `central_controller` | `5` | The [central atmospherics controller](Central-Atmospherics-Controller) itself |
| `central_controller_buffer` | `100000` | Its store, in FE, 1,000 to 10,000,000 |
| `heater` | `60` | A [heater](Heater) at full power, from its battery. Less below full power |
| `heater_watts` | `5000` | The most heat a heater adds, in W (not FE/t), 0 to 1,000,000. 0 stops heaters |
| `air_conditioner` | `60` | An [air conditioner](Air-Conditioner) at full power, from its battery |
| `air_conditioner_watts` | `5000` | The most heat an air conditioner removes, in W, 0 to 1,000,000. 0 stops them |
| `portable_pump` | `20` | A [portable pump](Portable-Pump) while it moves gas, from its battery |
| `portable_scrubber` | `15` | A [portable scrubber](Portable-Scrubber) while it moves gas, from its battery |
| `recharger` | `40` | A [recharger](Recharger), from its controller, while its battery has room |
| `recharger_rate` | `28` | What a recharger puts into its battery |
| `generator_output` | `40` | What a [generator](Generator) makes while it burns |
| `generator_buffer` | `8000` | The generator's own store, in FE, 1,000 to 30,000. It starts no new fuel while full |
| `generator_seconds_per_fuel` | `80` | How long one coal burns, in seconds, 1 to 1,600. Other fuels burn for this times their furnace burn time over coal's: a coal block 10 times as long, a stick 1/16 |

A [firelock](Firelock) draws nothing, so it has no key.

### `[pipes]`

How a [pipe](Pipe) network takes too much pressure. Each is measured over the air around a segment.

| Key | Default | Meaning |
|---|---|---|
| `burst_kpa` | `10132.5` | A network more than this over one segment's air bursts that segment, in kPa, 0 to 1,000,000. 10,132.5 is 100 atm. 0 turns bursting off |
| `leak_kpa` | `0.0` | A network more than this over one segment's air, and not bursting, leaks there, in kPa, 0 to 1,000,000. 0 turns leaks off. 7,599 is 75 atm |
| `leak_rate` | `0.01` | The share a second, 0 to 1, of what would even a leaking network out with the air that the leak lets out. An open pipe end is 0.163 |

### `[generators]`

The [thermoelectric generator](Thermoelectric-Generator) and the [gas turbine](Gas-Turbine).

| Key | Default | Meaning |
|---|---|---|
| `joules_per_fe` | `2.5` | The work in J that makes 1 FE in both, 0.01 to 1,000,000 |
| `teg_carnot_fraction` | `0.5` | The TEG's efficiency as a share of Carnot's for its two inlet temperatures, 0 to 1. It never beats the second law |
| `teg_buffer` | `100000` | The TEG's store, in FE, 1,000 to 10,000,000 |
| `circulator_friction_kpa` | `5.0` | How much higher a circulator's inlet must be than its outlet before gas moves, in kPa, 0 to 1,000 |
| `circulator_max_flow` | `500.0` | The most a circulator moves a second, in L at its inlet, 1 to 100,000 |
| `turbine_max_rpm` | `10000` | The turbine's top speed, 100 to 1,000,000 |
| `turbine_spin_energy_kj` | `500.0` | The shaft's energy at top speed, in kJ, 1 to 1,000,000: how slowly it spins up and down |
| `turbine_max_output` | `1000` | What it makes at top speed, in FE/t, 0 to 1,000,000; less as (rpm / top speed)^0.8 |
| `turbine_efficiency` | `0.8` | The share of an ideal expansion's work the turbine takes, 0 to 1 |
| `compressor_efficiency` | `0.8` | An ideal compression's work over what the shaft pays when the compressor pushes gas into a chamber above its buffer's pressure, 0.05 to 1 |
| `turbine_max_burn` | `4.0` | The most a turbine controller's burn rate can be set to, in mol of fuel a second, 0.01 to 100. A new controller burns 2 |
| `turbine_oxidizer_fraction` | `0.2` | The oxidizer's share of the chamber the compressor keeps it at, at least, 0 to 1 |
| `turbine_nozzle_flow` | `0.005` | The mol the turbine lets out each second for each kPa its chamber is above its exhaust, 0 to 10. Narrower keeps the chamber's pressure higher, so it takes more work from the gas |
| `turbine_max_flow` | `2500.0` | The most the turbine lets out a second, in L at the chamber, 0 to 1,000,000 |
| `turbine_friction` | `0.01` | The share of the shaft's energy lost a second, as heat in the chamber, 0 to 1 |
| `turbine_brake` | `0.3` | The share of the shaft's energy its brake takes a second while its controller is off, as heat in the chamber, 0 to 1. It stops a shaft with nowhere to send its power in about 20 s |
| `turbine_buffer` | `100000` | The turbine controller's store, in FE, 1,000 to 10,000,000 |

### Other sections

| Key | Default | Meaning |
|---|---|---|
| `[controller] thermostat_band_k` | `2.0` | How far, in K, 0 to 100, a room may drift from its controller's [thermostat](Area-Air-Controller#thermostat) target before its vents heat or its scrubbers cool. Each stops at the target. |
| `[controller] breach_drop_kpa` | `10.0` | A fall in a controller's room pressure within one atmos tick, in kPa, 0 to 1,000, that raises danger level 2 at once, as a breach does. Only for a preset with a lower pressure limit above 0, and only once the pressure is under its warning limit. 0 turns it off |
| `[central_controller] max_range_chunks` | `10` | How far a central atmospherics controller reaches from its own chunk, 1 to 32 chunks, as a square at any height. Also a new one's range. Lowering it lowers every range above it |
| `[central_controller] force_load` | `true` | Whether a central atmospherics controller keeps its own chunk and the 8 around it loaded. Off, each lets them go at its next step |
| `[containers] explosion_power_cap` | `16.0` | The most power a tank or canister explosion can have, 0 to 64. TNT is 4 |
| `[gear] hardsuit_slowdown` | `0.1` | The share of movement speed each hardsuit piece takes away, 0 to 0.25. At 0.1, the full suit leaves 60 %. 0 turns it off |
| `[radiators] conductance` | `20.0` | Each radiator pipe segment's heat exchange with the gas around it, in W/K, 0 to 10,000. 0 stops it; it still radiates in a vacuum |
| `[fluids] min_purity` | `0.99` | The least share, 0 to 1, that one gas must be of a pipe's contents for that gas to leave into [another mod's fluid tank](Datapack-Fluid-Gases). Only as much leaves as keeps what stays at this share. `0`: each gas leaves on its own |
| `[radiators] emissivity` | `0.9` | Each radiator pipe segment's emissivity in a vacuum, over 1 m², 0 to 1. 0 stops it radiating |
| `[gas_miner] rate` | `1000` | The most gas a [gas miner](Gas-Miner) adds a second, in mol, 1 to 100,000 |
| `[gas_miner] max_target` | `10000.0` | The highest target a gas miner takes, in kPa, 1 to 30,000 |
| `[gas_miner] open_air_wait` | `10` | How long a gas miner whose gas went to the open air waits, in seconds, 1 to 600 |
| `[gas_miner] anyone_can_change` | `false` | Whether every player can change a gas miner from its window. Off, only operators and players in creative can |
| `[ttv_triggers] signaler_range` | `128` | How far a [remote signaler](Remote-Signaler)'s signal reaches, in blocks, 0 to 30,000,000. 0 is the whole dimension |
| `[ttv_triggers] proximity_arming_delay` | `5` | How long an armed [proximity sensor](Proximity-Sensor) waits before it watches, in seconds, 0 to 60 |
| `[ttv_triggers] proximity_max_range` | `5` | The widest range a proximity sensor can be set to, in blocks, 1 to 16 |

## `zas_atmos-startup.toml`

Turns ZAS³ Atmospherics off, for a pack that wants the air alone. Turned off, it adds no blocks, items, recipes or loot, and no Ponder guides. The air works as before.

It's read once, when the game starts, and isn't synced: set the same value on the server and every client. Turning it off in a world that has its blocks and items removes them from that world.

| Key | Default | Meaning |
|---|---|---|
| `[content] enabled` | `true` | **Restart-only.** Whether ZAS³ Atmospherics' blocks, items, recipes and loot load |

## Debug switches

Add these to the server's Java command line. They act before any config is read.

| Property | Meaning |
|---|---|
| `-Dzas.geometry.profile=true` | Logs where the time goes when ZAS³ works out the gas shape of every block state at startup, and which states failed. Off by default |
