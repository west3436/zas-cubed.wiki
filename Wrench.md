# Wrench

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/wrench.png" width="96" height="96" align="right" alt="Wrench">

Turns and removes pipe parts.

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

It works on [pipes](Pipe), [end caps](Pipe-End-Cap), [valves](Manual-Valve), [connector ports](Connector-Port), [vents](Vent), [passive vents](Passive-Vent), [scrubbers](Scrubber), [pumps](Pressure-Pump), [filters](Filter), [mixers](Mixer), [radiator pipes](Radiator-Pipe), [radiator adaptors](Radiator-Adaptor), [heat exchangers](Heat-Exchanger) and the [water electrolyzer](Water-Electrolyzer). It doesn't work on [canisters](Canister) or portable machines.

The wrench acts before the block does, so using it on a part never opens its window.

## Turning

- Parts that only face sideways, such as the electrolyzer, turn about the vertical whatever face you click.
- Turning keeps a filter's or mixer's mirroring.
- Plain pipes, connector ports and a valve clicked on its end don't turn: they shape themselves to their neighbours.

## Removing

The wrench refuses if the part holds more than **2 atm (202.65 kPa) over** the pressure where its gas would go. It says "Pressurized: N kPa over ambient". Empty the line first, or mine the part with a pickaxe and take the blast of gas.
