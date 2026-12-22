# Changelog

## Unreleased

*Not in 1.3.0. Arrives with the next release.*

- A sealed room whose air matches the outside ends after 60 seconds again. With heat on, its walls kept it going for up to an hour.
- A room whose chunk unloads in the moment it ends comes back whole, rather than as a sealed zone that never vents.
- A room no longer loses extra heat through a wall it shares with a room in an unloaded chunk.
- Datapacks: a reaction that needs ignition and gives no flammability limits makes air flammable only where its reactants are.
- Datapacks and API: a block given a gas volume of 0 seals every face. Before, one with an open face stopped its room from forming.
- A pump, filter, mixer, water electrolyzer or circulator that a ship took away without its pipes, or left behind as its pipes went, doubled part of the gas in them. The gas is now shared out once between what moves and what stays.
- Pumps, filters, mixers, water electrolyzers, vents, scrubbers and rechargers worked two steps on the power for one when their power fell short. They now work only in the steps that were paid for: at half power, half as fast.
- A canister or portable whose drops another mod asked for without breaking it lost its gas when it was removed later. It releases it now.
- Another mod's pipes and pumps read an empty ZAS³ pipe as having no room for gas. It now says how much it takes.
- A primed tank transfer valve that fell out of the world kept falling for ever. It is removed now, as other things are.
- Linking a new turbine or compressor to a turbine controller no longer loads the chunk of the one it replaces.
- A `/reload` no longer freezes the server while ZAS³ rebuilds its block shapes, and rooms no longer open for a moment in the middle of one.
- After a crash, a new room can no longer take the number of a room saved before it.
- Setting `period_ticks` to 10 or less now works: `apply_delay_ticks` is cut to fit, with a warning in the log. Before, both settings went back to their defaults without a word.
- Gas of a gas that was removed from the data packs is reported in the log when it is dropped, also when a mod adds it or a ship brings it.
- A fire at the edge of the loaded area no longer loads the chunk beyond it.
- An ignition, a pin, or a ship's move that waits when the server or its dimension stops now ends, so a mod waiting on it isn't left hanging.
- The circulator's pipe fittings are drawn as fittings, the gauges' rims are closed from above, and the radiator pipe's ends are closed.
- The air sensor's icon is in the middle of its slot.
- An open airlock closes itself after its ship is assembled or taken apart. It stayed open.
- A firelock closed by an alarm stays shut when the controller that raised it unloads.
- An area air controller's alarm ends after 10 seconds without power, not at once, so firelocks no longer flap on low power.
- An airlock belongs to one airlock controller. The multitool refuses to link it to another, and says which one has it.
- An airlock unbolts if its controller was broken while the airlock was unloaded.
- Moving a ship a short way keeps each area air controller's zone power priority.
- **Recipes unlock in the recipe book,** once you have one of their ingredients. They can now be crafted with the game rule `doLimitedCrafting` on.
- **Water vapour never leaves a pipe as high-pressure steam,** only as ordinary steam. Ten degrees of heat no longer turns one into the other for Modern Industrialization's or NuclearCraft's turbines.
- NuclearCraft's exhaust, low-pressure and low-quality steam arrive at their own temperature, not 100 °C, so their vapour has to be heated before it is steam again.
- Only operators and players in creative can change a gas miner from its window. Anyone can still open it. A server can let everyone with `[gas_miner] anyone_can_change`.
- A gas tank in the hand no longer bobs every two seconds while you breathe from it, and a breath no longer starts again the block you are breaking.
- Windows show temperatures over 3,276.7 K and pressures, heat and power over 32,767 as they are. They stopped there without saying so.
- A filter's window offers every gas past the 94th. With a big datapack, some of those boxes changed the redstone setting instead.
- The analyzer's temperature colours follow the server's comfort band, and its dial and the gauge's follow the server's pipe burst pressure.
- Near many open pipe ends, a leaking pipe or tank always shows its jet, and the ends that can't all show at once take turns.
- The fire extinguisher uses no charges in creative.
- A room breached into a large space that runs into unloaded chunks no longer costs up to several milliseconds of work every tick while it waits.
- With heat on, building in a world with many sealed rooms costs much less: only the rooms around a changed block are looked at again.
- Two area air controllers in one room no longer fight over its vents and scrubbers. One runs each device, and the other takes over when that one goes.
- An area air controller powers its devices in full when they need more than its store of 10,000 FE each second. Eight vents heating at full power do.
- Firelocks and central controllers look only at the controllers, not at every loaded device, so large stations cost less each second.
- **Sable:** only the ship's own rooms go with it when it is built, split or taken apart. A room beside it, inside the box around the ship, went along before, without its walls, and one that was paused or already moving kept the whole ship's air from moving.
- **Sable:** if a newer Sable has changed what ZAS³ hooks into, the log says so once at start, and what is lost.
- Players' breath and hazard checks no longer wait for mobs'. With more mobs than `max_checks_per_tick` allows for, players could go unchecked: no suffocation, no damage, no internals.
- A mob's check that waits counts the time it waited, so a crowded server deals the same damage per second.
- A server with `allow-flight=false` no longer kicks a player that a breach or a vent holds up in the air.
- Dimensions' atmos ticks are spread over the second rather than all on one game tick.
- **JEI and EMI:** the 14% oxygen a fire needs is marked as for fires below autoignition. Hotter ones need only the 10 kPa.
- New in `zas-client.toml`: `[hud] side` puts the atmosphere alerts on the left or hides them, and `[hud] offset` moves them up or down.
- **Jade** now reads the thermoelectric generator, the gas turbine and its controller, and the gas miner.
- **Northstar:** a room that unloads no longer loads its chunks again, and a change in a large room is far cheaper.
- **Northstar:** a temperature regulator no longer shifts how warm a ZAS³ room is to Northstar's blocks.
- **Mekanism, Northstar, Create Aeronautics:** if a newer version of the mod no longer fits part of ZAS³'s support, the log says so once at start.
- **Ponder guides** for the gauge, the large gas tank, the thermoelectric generator, the gas turbine and the gas miner.
- **PneumaticCraft:** a slow leak at the open end of a tube fills the room. Before, it never reached it. A new leak counts from its first tick, and air vented for safety counts too.
- **PneumaticCraft:** one heat block passes at most 50 kW to its rooms, as Mekanism's and NuclearCraft's do. The new setting is `[heat] max_watts`.
- **NuclearCraft:** a fission reactor in a chunk that is loaded but doesn't run no longer heats its room.
- **KubeJS:** an error in a script's `thenAccept` is no longer lost. KubeJS's console shows it, with the script and the line.
- **Create Cosmonautics:** a client that leaves a server while a sealed room gives it air no longer takes that to the next server.
- **For addon authors:** the example addon's hazard deals damage of its own type, so none is lost at a short check interval. Its gas tank lets its gas out when broken. Its mover takes along the ticks blocks wait for, such as a pressed button's. It also shows an equipment slot of its own and `ZoneRelocatedEvent`.
- **CC: Tweaked:** a computer finds a firelock fitted to an airlock, and the upper half of a large gas tank, without the computer or modem being replaced.
- **CC: Tweaked:** a computer can change a gas miner only where the server lets anyone do so (`[gas_miner] anyone_can_change`, off by default). It can always read one.
- Other mods' pipes and computers notice when a device beside them is turned or changed.
- An area air controller's readings no longer go blank for a second when its preset or a threshold changes.

## 1.3.0

On [GitHub Releases](https://github.com/west3436/zas-cubed/releases/tag/v1.3.0). Changes since 1.2.0:

- **Crafting components come from SS13 Framework**, which ZAS³ includes, so mods built on it share one of each part. Their ids are now `ss13_framework:<name>`, such as `ss13_framework:machine_frame`; a world from 1.2.0 or earlier keeps every one, in chests and inventories alike. Recipes and names are unchanged, and they are listed in SS13 Framework's creative tab. A datapack overrides their recipes under `data/ss13_framework/recipe/`. See [Crafting components](Crafting-Components).
- **The multitool, wrench and crowbar come from SS13 Framework**, so mods built on it share them, and other mods' blocks can be linked, turned and pried with them. Their ids are now `ss13_framework:multitool`, `ss13_framework:wrench` and `ss13_framework:crowbar`; a world from 1.2.0 or earlier keeps every one, and a multitool keeps the controller it had selected, now shown in its tooltip. What they do to ZAS³'s blocks is unchanged, but for a few messages that are the framework's: "Select something to link to first" and "Cleared the multitool's buffer". They are listed in SS13 Framework's creative tab. See [Multitool](Multitool), [Wrench](Wrench) and [Crowbar](Crowbar).
- **Power under SS13 Framework's rules, and its batteries.** Devices are powered under the framework's power contract, so another mod's APC can power them: an area air controller goes on running a device an APC powers, without paying for it, and its Parts tab shows **By another**. The three batteries are the framework's, `ss13_framework:battery` and so on; a world from 1.2.0 or earlier keeps every battery with its charge, in chests, machines and rechargers. `#ss13_framework:batteries` is the battery tag now, and takes in `#zas_atmos:batteries`. See [Power](Power#other-mods-power) and [Batteries](Batteries).
- **API 1.3.0:** `Relocations.begin` with a `Destination`, `ZasApiProvider.beginRelocation` with one, and `RelocationTicket.destination()`, so a move can name where the blocks are going before they arrive. Additions only.
- **Station walls, reinforced walls and reinforced glass are in SS13 Framework's wall and window tags.** Its welder cuts walls apart, and leaves the pipe of a wall with a pipe in it in its network. The softsuit and hardsuit helmets shield your eyes from the welder's arc. See [Station walls and glass](Station-Walls-and-Glass#for-other-mods).
- **One preset switch for every mod.** The Normal/Hardcore preset is SS13 Framework's now, kept in `ss13_framework-presets.toml`, and sets the options of every mod built on the framework at once. `/zas preset` works as before; its option names show as `zas:<option>`, and `/ss13 preset` is the same command. A 1.2.0 world's preset and overrides in `zas-server.toml` are carried over the first time it starts. See [Presets](Presets#worlds-from-120).
- **Modern Industrialization, 2.2.27 and newer.** Its gases are ZAS³ gases, in its tanks and in ZAS³'s pipes: oxygen, nitrogen, hydrogen, methane, argon, helium, helium-3, chlorine, deuterium, tritium, and ethylene as ethene. Its steam is water vapour at 100 °C. Any mod's high-pressure steam, `#c:high_pressure_steam`, is water vapour at 110 °C or its own temperature if hotter. See [Modern Industrialization](Modern-Industrialization).
- **Flung bodies tumble.** Players and mobs a breach lifts off their feet tumble end over end until they land, on any model and with no other mod. Your own view never spins. A client setting, `[effects] tumble`, turns it off. See [Airflow](Airflow#tumbling).
- **Sable ships:** working devices on board are heard where the ship is, vents and scrubbers puff there, and a player carried towards a hole one block high in the hull crawls through it. See [Sable](Sable#on-board).
- **Create Cosmonautics, 26.08.291 and newer.** A sealed, pressurised room is breathable in deep space and on its Moon, and so are internals; in the open its own check stands. See [Create Cosmonautics](Create-Cosmonautics).
- **Create: Northstar – Redux, 0.6.6 and newer.** Planets have real vacuum or air from Northstar's data, a pressurised room is breathable without an oxygen sealer, and Northstar's torches, furnaces, engines and oxygen detector see the room's oxygen and take what they burn from it. Its suits protect and their oxygen is breathed without the internals key, its sealers' areas are breathable under the Normal preset, and its own suffocation and temperature damage gives way to ZAS³'s. See [Create: Northstar – Redux](Northstar).
- **Thermoelectric generator.** A core between two circulators makes FE from a hot and a cold gas loop: it moves heat from the hot stream to the cold one and turns up to half of what Carnot allows into power. Circulators need no power and pass gas while their inlet is 5 kPa higher. See [Thermoelectric generator](Thermoelectric-Generator).
- **Gas turbine.** A compressor and a turbine in the walls of a sealed chamber, on one shaft, run by a turbine controller. The compressor feeds the chosen fuel and oxidizer from a pipe network at the controller's burn rate, the controller sparks a linked igniter, and the turbine makes up to 1,000 FE/t as the gas leaves, into the controller's store. See [Gas turbine](Gas-Turbine).
- New settings in `[generators]` in `zas_atmos-server.toml`. Both are CC: Tweaked peripherals, `zas_teg` and `zas_turbine_controller`.
- **Thermostat.** An area air controller holds its room at a target temperature: its vents heat and its scrubbers cool, each up to a heater's or air conditioner's power, paid from what its parts leave over. Off by default; switch it on in the Mode tab. A computer reads and sets it. See [Area air controller](Area-Air-Controller#thermostat).
- **Pipe overpressure is configurable.** `[pipes] burst_kpa` sets the pressure at which a pipe network bursts, or turns bursting off, and `leak_kpa` lets a network leak with a hiss below it, faster the higher the pressure. Leaks are off by default. See [Pipe](Pipe) and [Server configuration](Server-Configuration#pipes).
- **Redstone setting.** Pumps, filters, mixers, the water electrolyzer, vents, scrubbers, heaters, air conditioners, the portables and the generator have a Redstone row in their window: ignored, high or low. Redstone only stops a device, never starts it; held, it draws no power. Ignored is the default, so placed devices run as before. See [Automation](Automation).
- **Comparators** read canisters and large gas tanks (pressure over their 9,120 kPa rating), tank holders, the portables, heaters and air conditioners, the recharger, the water electrolyzer and the generator, on one scale: 0 only when empty, 15 when nearly full.
- **Air sensor as a sensor.** A comparator reads its pressure, 0 to 2 atm, or the temperature or a gas's share; sneak and use it to turn it. It works without an airlock controller.
- **CC: Tweaked.** Every device with a redstone setting has `getRedstoneMode` and `setRedstoneMode`. The gauge, air sensor, large gas tank, tank holder, recharger, igniter, fire alarm, firelock and a placed tank transfer valve are peripherals; the last four read only. See [CC: Tweaked](CC-Tweaked).
- **Gas miner.** A creative block that fills the room in front of it with any gas, at a temperature you set, up to a target pressure. A computer can set it too. See [Gas miner](Gas-Miner).
- **TTV triggers.** A [remote signaler](Remote-Signaler) or a [proximity sensor](Proximity-Sensor) fits a tank transfer valve in place of its timer. Armed, the valve opens on a matching signal, or when something living comes near. See [Tank transfer valve](Tank-Transfer-Valve#triggers).
- A vent on a [Sable](Sable) ship taken apart a quarter turn round came back facing the way it had faced on board, away from its pipe, and so did scrubbers, passive vents, caps, canisters, portables, rechargers, heat exchangers and radiator adaptors in any structure placed turned. Every ZAS³ block now turns with what it is part of, pipes' arms too, and an upright filter or mixer takes its side port round.

## 1.2.0

On [GitHub Releases](https://github.com/west3436/zas-cubed/releases/tag/v1.2.0). Changes since 1.1.0:

- **Other mods' gas tanks.** A ZAS³ pipe joins any mod's fluid tank of oxygen, hydrogen, steam or another gas, matched by shared fluid tags such as `#c:oxygen`, and other mods' fluid pipes fill and drain ZAS³'s pipes. 1 mB is 1 L at one atmosphere, for every mod: the setting moved from `zas-mekanism-server.toml` to `[units]` in `zas-server.toml`. A datapack maps more tags. See [Fluid gases](Datapack-Fluid-Gases).
- **Rooms move with their blocks.** A mod that moves blocks, such as a ship that takes off or a sub-level, can carry the rooms inside along, into another dimension too. They keep their gas, temperature and pins, nothing breaches or vents on the way, and ZAS³'s pipes, devices and controllers keep their gas and links. Two new settings in `[atmos]`: `relocation_max_cells` and `relocation_timeout_seconds`. See [Moving blocks with their air](API-Guide#moving-blocks-with-their-air).
- **API 1.2.0:** `Millibuckets`, `GasPurity` and `GasHandlerView`, and `ZasApiProvider.litresPerMillibucket()`. `Relocations`, with `shownAt`, `RelocationTicket`, `Destination`, `RelocationResult` and `RelocationOutcome`, and the events `ZoneRelocatedEvent` and `BlocksMovedEvent`. Additions only.
- **PneumaticCraft: Repressurized, 8.0.3 and newer.** Pneumatic Armor is rated as the softsuit, and its air feeds your internals. Machines and tubes that leak fill the room with standard air, and its heat blocks warm and cool the rooms they stand in. See [PneumaticCraft](PneumaticCraft).
- **Applied Energistics 2, 19.0.24 and newer.** Each gas is a type of stack in ME, shown in moles with its icon. Storage buses keep gas in large gas tanks, pipes and connector ports, or any mod's gas block; import and export buses move it in and out, gas by gas. With EMI, drag a gas onto a bus's filter. Gas leaves ME at 293.15 K, which a server can change. See [Applied Energistics 2](Applied-Energistics-2).
- **Create Aeronautics, 1.3.0 and newer.** Balloons, wings and propellers follow the density of the open air: less lift in thin or hot air, none in a vacuum, unchanged in the Overworld. A dimension with no air of its own takes it from Sable's `dimension_physics` `base_pressure`. A server setting turns each off. See [Create Aeronautics](Create-Aeronautics).
- **NuclearCraft: Neoteric, 1.3.2 and newer.** Its gases are ZAS³ gases, in its tanks and in ZAS³'s pipes: argon, neon, helium, helium-3, radon, fluoromethane and seven toxic ones that a gas mask filters. Its steams are water vapour at their own temperatures. A fission reactor's heat warms the room it stands in, and the HEV suit is rated as the MekaSuit. With Nuclear Radiation, ZAS³'s masks keep its radioactive gas out. Chlorine, sulfur dioxide, ethene, deuterium and tritium, which it shares with Mekanism, now come with either mod, and another mod's fluids of them join a pipe. See [NuclearCraft](NuclearCraft).
- **Sable, 2.0.0 and newer.** Rooms on its moving structures, such as Create Aeronautics' ships, keep their air when the structure is built, split, taken apart, unloaded and reloaded, and across a restart. You breathe the cabin you stand in, and the HUD and hazards read it; a hole in the hull lets in the dimension's open air, and hisses, puffs and pushes at the hole where the ship is. A gas fire or a fire alarm on board is heard where the ship is. The analyzer and the controllers name blocks on board where the ship is. See [Sable](Sable).
- **ME gas cells.** Gas storage cells, 1k to 256k, hold gas in AE2's drives and ME chests, 325,120 mol of one gas in a 1k, up to 18 gases each. Portable gas cells carry their own terminal. Make them from a gold gas cell housing and AE2's storage components; an empty cell comes apart again. See [Applied Energistics 2](Applied-Energistics-2#gas-cells).
- Internals stayed on after the mask or the tank was taken away, so pressing **I** to put them back on switched them off. They now switch off on their own within 2 seconds and say why, and a respawn without a mask and tank starts with them off. An empty tank still leaves them on.
- EMI and other recipe viewers show names for ZAS³'s tags, such as Shows HUD and Batteries.

## 1.1.0

On [GitHub Releases](https://github.com/west3436/zas-cubed/releases/tag/v1.1.0). Changes since 1.0.0:

### Devices and gear

- **Pipes through station walls.** Use a pipe on a station wall or a reinforced station wall and it goes into the wall, which stays sealed, so a run passes from one room to the next with no gap. Use a wall on a placed pipe to build the wall round it; a wrench takes the pipe back out. See [Station walls and glass](Station-Walls-and-Glass#pipes-through-walls).
- **Floor grille.** A grating of dark iron bars, made from iron bars: a full block, sealed and walkable, that you see through. Use a pipe on it, or use it on a placed pipe, and the pipe lies in it and shows through; a wrench takes the pipe back out and leaves the grille. See [Floor grille](Floor-Grille).
- **Large gas tank.** A fixed 10,000 L store standing upright, two blocks high, that joins a pipe network from below, or a connector port under it: ten canisters' worth in two blocks. It has no window; read it with the analyzer, Jade or a gauge. It starts grey and takes a dye, is rated as a canister is, and drops empty. See [Large gas tank](Large-Gas-Tank).
- **Gauge.** A small dial you place on a pipe, any pipe part, a pump, filter or mixer, a canister or either half of a large gas tank, as a lever. Its needle shows the pressure, the temperature or one gas's share at a glance; use it to change which. A comparator reads it. See [Gauge](Gauge).
- **Labels.** Name a vent, scrubber, pump, controller or any other part a controller links, so several of one kind can be told apart. Set one with an item renamed in an anvil, a renamed name tag, or the pencil in the device's window title. The label shows in the area air controller's and central controller's lists, the airlock controller's slots, the multitool's messages, the window title and Jade. See [Labels](Labels).

### Other mods

- **CC: Tweaked, 1.113.0 and newer.** Every device with a window is a peripheral: a computer reads what the window shows and sets what the window can set, under the same limits. The controllers' lists give each part's [label](Labels). A computer on an area air controller gets an event when the room is breached, sealed, catches fire or has its last fire go out. See [CC: Tweaked](CC-Tweaked).
- **Curios, 9.2.0 and newer, and Accessories, 1.1.0-beta.3 and newer.** Tanks work from the back and belt slots and masks from the head slot (Accessories: face), and internals look there after your armour and before your offhand. See [Curios and Accessories](Curios-and-Accessories).
- **KubeJS, 2101.7.0-build.131 and newer.** A pack's server scripts hear zone, fire and open-air events, call `Atmospheres`, `Breathing`, `GasMutations`, `HeatMutations`, `ZonePins` and `Fires`, and register gas hazards and a dimension's open air. A reload leaves exactly what the scripts register now. See [KubeJS](KubeJS).
- **Ponder guides with Create.** The animated guides are now part of ZAS³ and show with [Create](https://modrinth.com/mod/create) 6.0.10 or newer, which brings Ponder. ZAS³ Ponder now only brings Ponder and Flywheel, for players without Create. See [Getting started](Getting-Started#installing).

### Changes

- **Fusion 1.2.9 or newer** for the station blocks' connected textures, up from 1.1.1.
- **Ponder guide text** for resource packs and translations: its keys now start with `zas_atmos.ponder.` instead of `zas_ponder.ponder.`, and its category is `zas_atmos:atmospherics`.

### Fixes

- A cable or computer that was already beside a central atmospherics controller when the console was placed could miss the console's three blocks other than the lower left one, until it was replaced. It now sees all four.

### For mod developers

- **API 1.1.0:** `ExtraSlots`, with `ExtraSlotProvider`, `ExtraSlotVisitor` and `ExtraSlotKind`. A mod with equipment slots of its own registers them, and tanks and masks work from them. Additions only. On Maven Central and the release. See [Suits and life support](API-Guide#suits-and-life-support).

## 1.0.0

The first full release, on [GitHub Releases](https://github.com/west3436/zas-cubed/releases). Changes since the 0.1.0 beta:

### Other mods

- **Mekanism, 10.7.15 and newer: chemicals as gases.** Oxygen, hydrogen, water vapour, steam, chlorine, hydrogen chloride, sulfur dioxide, ethene, deuterium, tritium and fusion fuel are ZAS³ gases, at 1 mB to 1 L. The map is a datapack format. See [Mekanism](Mekanism).
- **Mekanism: tubes, tanks and pipes.** Pressurized tubes, tanks and machines connect straight to pipes, with no block in between. Chemicals enter a pipe up to 4,500 kPa; gas leaves a pipe only while it is at least 99 % one gas. Nitrogen, carbon dioxide, nitrous oxide, carbon monoxide and methane are Mekanism chemicals, so its tanks and tubes hold every gas ZAS³ ships. See [Mekanism](Mekanism#tubes-tanks-and-pipes).
- **Mekanism: venting.** Gas that Mekanism deletes is released into the room: chemical tanks, electrolytic separators and industrial turbines set to dump, dump buttons, gauge droppers and broken tubes. Capped at 20,000 mB a second from each source. Chlorine, hydrogen chloride and sulfur dioxide harm in tiny amounts: vent those outdoors. To vent on purpose, put a passive vent on a pressurized tube or against a machine's output. See [Mekanism](Mekanism#venting).
- **Mekanism: breathing gear.** A running Scuba Mask and Scuba Tank supply oxygen anywhere and filter toxic gases, at Mekanism's own 1 mB a tick; a whole MekaSuit protects against every pressure and temperature; the Inhalation Purification Unit filters toxic gases. See [Mekanism](Mekanism#breathing-gear).
- **Mekanism: heat.** Mekanism's heat blocks (heaters, conductors, boilers, reactor ports and the rest) exchange heat with the room they stand in, at 10 W/K a face and at most 50 kW a block or multiblock by default. A running Fusion Reactor makes a sealed room deadly in about 10 to 15 minutes unless it is cooled. See [Mekanism](Mekanism#heat).
- **Ad Astra, 1.16.26 and later 1.16 versions.** Planets have real vacuum or air, a pressurised room is breathable without an oxygen distributor, Ad Astra's suits protect and their oxygen is breathed without the internals key, and Ad Astra's own oxygen and temperature damage gives way to ZAS³'s. See [Ad Astra](Ad-Astra).
- **Jade, 15.1.6 and newer 15.x.** Looking at a pipe, canister, tank holder or device shows its pressure, temperature and gases, in your units. See [Jade](Jade).
- **JEI and EMI.** With either installed, every gas and every gas reaction has a page in the recipe viewer, and a gas's uses and recipes list the reactions that take and make it. See [JEI and EMI](JEI-and-EMI).

### Fixes

- A sealed room holding a harmful trace of gas, such as carbon monoxide, no longer turns back into open air a minute after everyone leaves.
- A room holding a harmful trace of gas no longer turns into open air the moment a wall is opened. It stays a zone and vents the gas at the ordinary rate, until the gas is under half its lowest hazard threshold.
- A harmful trace of gas now spreads through an open door to the room next door, until the two rooms are alike. Before, it stayed on its side.
- In another mod's breathable area, such as an Ad Astra oxygen distributor's, `/zas life` reported the open air's pressure, temperature and damage instead of the area's, and a creative player holding an analyzer saw the open air's pressure and temperature on the HUD beside the area's oxygen.
- `/zas life` listed toxic gas and too little oxygen as hazards with no damage beside them. Its damage line now has both.
- Nausea from a gas showed its icon and never wobbled the view. It does now, and Blindness from a gas no longer lets the room flash through.
- Switching internals on or off took effect at the next breath check, up to 2 seconds later. It now takes effect on the next tick.
- A toxic gas that harms at a small amount, such as chlorine, read `0.0 kPa` on the HUD while it hurt. A warning or danger reading under 0.1 of your pressure unit now has two significant figures, and so has a trace in the analyzer's list.
- In another mod's breathable area, such as an Ad Astra oxygen distributor's, the analyzer read the open air, 0 kPa on the Moon, while the HUD showed the area's. It now reads the area's air and says "Local air".
- An analyzer used on a Mekanism chemical tank read the room's air. It now reads the tank, and any other mod's block that provides the gas-handler capability.
- Switching internals on with no mask or helmet, no tank, or an empty tank left them on, waiting. They now stay off and say why.

### Changes

- Shorter messages over the hotbar for internals, magnetic boots, filling a tank, a locked-down firelock, the wrench and the fire extinguisher. Internals name the slot of the tank they breathe from.

### For mod developers

- **API 1.0.0.** Additions only since 0.1.0: nothing was removed or changed. The API is stable from here: only a new major version may break it, and nothing is removed without being deprecated first. See [Versioning](API-Guide#versioning).
- **Pipe parts are gas handlers** (`IGasHandler`): pipes, caps, valves, connector ports and devices' pipe faces. Another mod's pipes and machines can join a pipe network, and their fills stop at 4,500 kPa. The analyzer reads any block that provides the capability, on the face used or for no face.
- **For space mods:** `Atmospheres.preset` and `zoneTouches`, `Fires.canBurnIn`, `LocalAtmospheres` and its `at(level, point)`, `AmbientSeeds`, and `IInternalSupply.ITEM` and `alwaysOn()` for a suit's own oxygen. See [Working with a space mod](API-Guide#working-with-a-space-mod).
- **Gases:** `GasProperties.isDefined(gas)`, `defined()`, `translationKey(gas)` and `name(gas)`.
- **Readings:** `DisplayUnits.reading(value, decimals)` writes a number as the HUD and the analyzer do, keeping two significant figures of a trace.

## 0.1.0 (beta)

The first release, a public beta on [GitHub Releases](https://github.com/west3436/zas-cubed/releases). Everything below is new.

### The air (ZAS³)

- **Zones.** Sealed rooms whose air has changed hold their own gas mixture, with pressure, temperature and eight gases. Open air and caves are never simulated. See [Zones and pressure](Zones-and-Pressure).
- **Venting and airflow.** Breaches vent through each opening. Rushing air pushes items, mobs and players, can throw them into walls, and under Hardcore breaks glass. See [Airflow](Airflow).
- **Heat.** Walls conduct heat by material; furnaces and fires warm rooms; vacuum takes heat by radiation. See [Heat](Heat).
- **Fire.** Fires, furnaces and campfires need oxygen and make CO₂ and, when starved, CO. Hydrogen, methane and carbon monoxide burn as gas fires. Hot gas sets blocks alight. See [Fire](Fire).
- **Breathing and hazards.** Hypoxia, toxic gases, decompression, barotrauma, frostbite and burns, each with its own damage type. Plants turn CO₂ back into oxygen. See [Breathing and hazards](Breathing-and-Hazards).
- **HUD and sounds.** Alert icons for bad air, an internals indicator, airflow particles, hissing and fire sounds, and sound that fades in thin air. See [HUD and sounds](HUD-and-Sounds).
- **Two presets,** Normal and Hardcore, and per-dimension open air, including a hot CO₂-laden Nether and a thin, cold End under Hardcore. See [Presets](Presets).
- **Datapacks** for gases, open air, reactions, fuels, ignition, hazards, protection, heat and block geometry. See [Datapacks](Datapacks).
- **Commands:** `/zas` to inspect and edit zones, add gas, switch presets and profile. See [Commands](Commands).

### Devices and gear (ZAS³ Atmospherics)

- **Ships in the ZAS³ jar.** Packs that want the air alone can turn it off in [`zas_atmos-startup.toml`](Server-Configuration#zas_atmos-startuptoml).

- **Pipes:** pipe, end cap, manual and redstone valves, connector port, radiator pipe, radiator adaptor and heat exchanger. See [Pipe networks](Pipe-Networks).
- **Pipe machines:** pressure pump, volume pump, filter, mixer and water electrolyzer.
- **Room devices:** vent, scrubber, passive vent, heater, air conditioner and igniter.
- **Gas storage:** canister, portable pump, portable scrubber and tank holder.
- **Control:** area air controller, central atmospherics controller, fire alarm, airlock controller and air sensor.
- **Doors:** airlock, large airlock and firelock, which also fits into vanilla doors and airlocks.
- **Power:** generator, recharger and three batteries. No cables: controllers power their rooms. See [Power](Power).
- **Building blocks:** station wall, reinforced station wall and reinforced glass, with connected textures when Fusion is installed.
- **Tools:** atmos analyzer, multitool, wrench, crowbar, fire extinguisher and tank transfer valve. The tank transfer valve can also be placed on the ground and primed where it stands.
- **Breathing gear:** gas tanks, breath and gas masks, softsuit, hardsuit, magnetic boots, and internals. See [Suits and internals](Suits-and-Internals).
- **Windows** in the style of Space Station 13's interfaces, in the units each player picks.
- **19 crafting components.** See [Crafting](Crafting).
- **A bike horn,** found in dungeon and stronghold chests. See [Bike horn](Bike-Horn).

### ZAS³ Ponder

- An optional client addon with animated Ponder guides to the devices.

### For mod developers

- **The ZAS³ API** (`zas-api`): read and change the atmosphere, add gases, reactions and open air, give items protection and life support, and listen to zone events. Mods can bundle it and still run without ZAS³ installed. See the [API guide](API-Guide). Its jars, with sources and javadoc, are attached to the GitHub release. It goes to Maven Central at 1.0.0.
