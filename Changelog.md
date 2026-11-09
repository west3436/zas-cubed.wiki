# Changelog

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
