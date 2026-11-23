# Generator

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/generator.png" width="96" height="96" align="right" alt="Generator">

Burns furnace fuel to make power for an [area air controller](Area-Air-Controller) or a [central atmospherics controller](Central-Atmospherics-Controller). It doesn't use the air: no oxygen, no smoke, no heat. It works in a vacuum and can't start a fire.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Furnace</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/generator.png" width="48" height="48" alt=""><br><b>Generator</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. Place it **against a controller**. The controller takes power from it. Devices next to it get nothing: power only reaches them through a controller. See [Power](Power).
2. Put fuel in its slot. Hoppers can feed it.

Other mods' cables can take power from it too.

## Fuel

Anything that burns in a furnace, except items that leave something behind, such as a lava bucket. Fuel burns as long as it would in a furnace: **coal for 80 seconds.** A server can change this.

It starts a new item only when its store has room.

## The window

A fuel slot, a burn bar with the seconds left, and its store, "X / 8,000 FE".

## Numbers

| | |
|---|---|
| Output | 40 FE/t while burning |
| Store | 8,000 FE |
| One coal | 64,000 FE |

**Example:** a controller (5 FE/t), a vent (10), a scrubber (15) and a fire alarm (1) use 31 FE/t. One coal lasts them about 103 seconds; a stack about 1.8 hours.

## Notes

- It glows while burning.
- Breaking it drops its fuel. Its stored power is lost.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. Held, it keeps the fuel it was burning. A comparator reads its store of FE. See [Automation](Automation#redstone-setting).
