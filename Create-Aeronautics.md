# Create Aeronautics

With [Create Aeronautics](https://modrinth.com/mod/create-aeronautics) installed, its balloons, wings and propellers [follow the open air](#lift-follows-the-air): they lift less in thin or hot air and not at all in a vacuum. A dimension with no air of its own can [take it from Sable's data](#air-from-sables-data).

Nothing is needed but the mods: the adapter is inside the ZAS³ jar and turns itself on. Aeronautics needs Create and Sable, as it always does.

| | |
|---|---|
| Supported | Create Aeronautics 1.3.0 and newer, for Minecraft 1.21.1 |
| Older Aeronautics | The adapter stays off, with one warning in the log. All the mods still run |
| No Aeronautics | Nothing of the adapter loads |

## Lift follows the air

Aeronautics' craft lift by the air pressure Sable gives each height. With ZAS³, that pressure is multiplied by **how dense the dimension's open air is next to standard air** (101.325 kPa, 79 % nitrogen, 21 % oxygen, at 20 °C).

| Open air | Lift |
|---|---|
| The Overworld, or anywhere with standard air | Unchanged |
| Air at half the pressure | Half |
| Air at twice the temperature in kelvin | Half |
| The Nether under the Normal [preset](Presets), air at 40 °C | 94 % |
| The End under Hardcore, 40 kPa at −10 °C | 44 % |
| 0.6 kPa of CO₂ at −63 °C, as on Mars | 1.3 % |
| A vacuum | None |

- **Everything that reads Sable's pressure** follows it: balloons, wings, propellers, hot air burners, steam vents and Sable's floating blocks. Simulated's altitude sensor reads the lower pressure too.
- **The dimension's air,** as the [ambient](Datapack-Ambients) has it under the preset in force. Sable's own fall-off with height stays as it was.
- **Both count:** where Sable's data and a datapack or another mod both thin a dimension's air, lift drops for both.
- **Inside a sealed room** a craft still feels the open air: lift doesn't read a room's gas.
- **Changes reach every player at once:** a new ambient, a preset switched, a datapack reloaded, a setting changed. Players' games apply what the server sends.

## Air from Sable's data

Sable's `dimension_physics` data can give a dimension a `base_pressure`, as a space mod does for a moon. ZAS³ takes that dimension's open air from it **when nothing else gives the dimension its air**: no [datapack ambient](Datapack-Ambients) and no mod's provider.

- `base_pressure` 0 is a vacuum.
- Anything else is standard air at that many times 101.325 kPa, at 20 °C. Sable's data has no temperature.
- A dimension with no entry, or whose entry leaves `base_pressure` out, isn't covered.
- **Lift there is Sable's own,** since its pressure already holds the `base_pressure`. ZAS³ doesn't count it twice.

The Overworld, the Nether and the End have ZAS³'s own ambients, so this never applies to them.

## Settings

`zas-aeronautics-server.toml`, a [server config](Server-Configuration): `config/`, or `<world>/serverconfig/` for one world. The file exists only with Create Aeronautics installed. Changes need no restart.

| Key | Default | Meaning |
|---|---|---|
| `[lift] follow_ambient` | `true` | Lift follows the open air's density. `false`: Sable's pressure as it is, everywhere |
| `[ambient] seed_from_dimension_physics` | `true` | A dimension with no air of its own takes it from Sable's `base_pressure`. `false`: standard air, as without the adapter |
