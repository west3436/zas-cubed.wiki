# Wrench

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/wrench.png" width="96" height="96" align="right" alt="Wrench">

Turns and removes pipe parts.

*Not in 1.2.0.* The wrench is **SS13 Framework**'s item, which ZAS³ includes, so every mod built on the framework shares one: its id is `ss13_framework:wrench`, where 1.2.0 had `zas_atmos:wrench`. Worlds from 1.2.0 and earlier keep theirs, in chests and inventories alike. It is listed in SS13 Framework's creative tab, no longer ZAS³'s, and its recipe is unchanged; a datapack overrides it at `data/ss13_framework/recipe/wrench.json`. What it does to ZAS³'s blocks is still ZAS³'s, and is as below.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72"></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/wrench.png" width="48" height="48" alt=""><br><b>Wrench</b></td></tr>
<tr><td width="96" height="72"></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72"></td></tr>
<tr><td width="96" height="72"></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72"></td></tr>
</table>

## Using it

| Action | Effect |
|---|---|
| Use | Turns the part a quarter turn clockwise, seen from the face you clicked. Clicking along its axis flips it |
| Sneak and use | Removes the part. It drops as an item and its gas goes into the block it stood in |

It works on [pipes](Pipe), [end caps](Pipe-End-Cap), [valves](Manual-Valve), [connector ports](Connector-Port), [large gas tanks](Large-Gas-Tank), [vents](Vent), [passive vents](Passive-Vent), [scrubbers](Scrubber), [pumps](Pressure-Pump), [filters](Filter), [mixers](Mixer), [radiator pipes](Radiator-Pipe), [radiator adaptors](Radiator-Adaptor), [heat exchangers](Heat-Exchanger) and the [water electrolyzer](Water-Electrolyzer). It doesn't work on [canisters](Canister) or portable machines.

On a [pipe in a station wall](Station-Walls-and-Glass#pipes-through-walls), sneak and use takes the pipe out and leaves the wall. The pipe and its gas come out of the face you clicked, and the pressure limit below is measured against the air on that side. A pipe in a [floor grille](Floor-Grille) comes out the same way, and the grille is left.

The wrench acts before the block does, so using it on a part never opens its window.

## Turning

- Parts that only face sideways, such as the electrolyzer, turn about the vertical whatever face you click.
- Turning keeps a filter's or mixer's mirroring.
- Plain pipes, connector ports and a valve clicked on its end don't turn: they shape themselves to their neighbours. A large gas tank doesn't turn either: it has no front.

## Removing

The wrench refuses if the part holds more than **2 atm (202.65 kPa) over** the pressure where its gas would go. It says "Pressure is too high". Empty the line first, or mine the part with a pickaxe and take the blast of gas.

A large gas tank comes down as one part, whichever half you click.
