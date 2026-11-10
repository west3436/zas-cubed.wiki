# Heat

Every zone has a temperature. Heat moves through walls, comes from fires and machines, and leaves through pipes.

## Through walls

A zone loses or gains heat through its walls, floor and ceiling, toward whatever is beyond them. How fast depends on the blocks: stone passes heat, wool hardly any, and [station walls and reinforced glass](Station-Walls-and-Glass) none at all.

- Heat passes through up to 3 blocks of wall. Beyond that counts as ground at the outside temperature.
- Lava, magma, ice and snow blocks in a wall are hot or cold sources.
- **Open air never changes temperature.** Heat a room loses to it is simply gone.
- Next to vacuum, a wall also loses heat by glowing.
- Near-vacuum (under 1 % of normal air) holds and passes no heat.

**Example:** a 3 × 3 × 3 stone room drifts toward the outside temperature over a few minutes. A lit furnace inside (5 kW) keeps it about 54 K warmer than outside.

## Sources of heat

| Source | |
|---|---|
| [Heater](Heater) | Up to 5 kW, to a setpoint |
| Furnaces, smokers and campfires | 5 kW each while lit. They use oxygen: see [Fire](Fire) |
| Blast furnaces and fire | 10 kW each |
| Burning gas | A lot, quickly |
| [Air conditioner](Air-Conditioner) | Takes up to 5 kW out |

With Mekanism installed, its heat blocks exchange heat with the zone they touch: see [Mekanism](Mekanism#heat).

## Pipes

Gas in pipes keeps its own temperature.

- **[Radiator pipes](Radiator-Pipe)** swap heat with the air or vacuum around them.
- **[Heat exchangers](Heat-Exchanger)** swap heat between two pipe networks without mixing the gas.

## Temperature and you

Air above 360 K burns and below 220 K freezes. See [Breathing and hazards](Breathing-and-Hazards#temperature). A hot zone can also set blocks alight: see [Fire](Fire#blocks-catching-fire).
