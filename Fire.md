# Fire

Fire needs oxygen. In a sealed room it uses the oxygen up, fills the room with CO₂ and heat, and goes out. Flammable gas mixtures burn as gas fires.

## Oxygen for fire

Anything burns only where the air has **at least 14 % O₂ and at least 10 kPa of O₂.**

Below that:

- Vanilla fire goes out, and flint and steel won't light it.
- Furnaces, smokers and blast furnaces pause. They keep their fuel and progress, and carry on when the air is good again.
- Campfires go out.

Below 18 % O₂, burning makes some carbon monoxide as well as CO₂.

## Furnaces and fires in a room

In a [zone](Zones-and-Pressure), each lit furnace, smoker or campfire uses about 46 mol of O₂ an hour, makes as much CO₂, and heats the room by 5 kW. Blast furnaces and fire use twice that.

**Example:** one furnace in a sealed 3 × 3 × 3 room takes the O₂ from 21 % to 14 % in about 1.7 hours. Then it stops.

Outside zones, burning changes nothing.

## Gas fires

Hydrogen, methane and carbon monoxide burn when mixed with enough oxygen. Nitrous oxide feeds a fire as oxygen does.

| Fuel | Burns between | Lights by itself at |
|---|---|---|
| Hydrogen | 4 and 75 % | 858 K |
| Methane | 5 and 15 % | 810 K |
| Carbon monoxide | 12.5 and 74 % | 882 K |

The range widens in hotter gas. With [JEI or EMI](JEI-and-EMI) installed, each fuel's burning is a page under **Gas Reactions**.

A mixture that can burn lights from:

- Fire, lava, lit campfires and torches next to it.
- Flint and steel used beside it.
- Lightning and explosions.
- An [igniter](Igniter).
- Its own heat, above the "lights by itself" temperature. Then only 10 kPa of O₂ is needed.

Redstone sparks are off by default. Pack makers can change all of this: see [Datapack: fire and reactions](Datapack-Fire-and-Reactions#ignition-sources).

### How a gas fire burns

- The fire shows as a glowing haze with flames. It lights its surroundings fully, hurts anything inside it, and sets it alight.
- Each burning block burns 375 L of gas a second, and spreads to each neighbouring block whose gas can burn at 30 % a second.
- It goes out when the fuel or the oxygen runs out.
- The burning heats the gas fast. The heat can light blocks and hurt anyone in the room.
- Gas fires don't explode.

Put one out with a [fire extinguisher](Fire-Extinguisher). A hot room still full of fuel and oxygen can relight. A room's [fire alarm](Fire-Alarm) closes its [firelocks](Firelock) to stop the fire spreading.

## Blocks catching fire

Hot gas sets flammable blocks beside it alight:

- Wool, carpets and leaves from 500 K.
- Other flammable blocks from 573 K (300 °C).

The hotter the gas, the more likely each second. A gas fire also lights flammable blocks next to it, as vanilla fire does. Wool catches about 30 % of the time each second.

Only blocks vanilla calls flammable can catch. Fire spread follows the `doFireTick` game rule.
