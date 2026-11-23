# Pressure pump

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pressure_pump.png" width="96" height="96" align="right" alt="Pressure Pump">

Pushes gas from the pipe behind it into the pipe in front, until the front reaches a target pressure.

## Recipe

<table>
<tr><td width="96" height="72"></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td width="96" height="72"></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pressure_pump.png" width="48" height="48" alt=""><br><b>Pressure Pump</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. **Place it in a pipe line, looking the way the gas should go.** The input is at the back, the output at the front, and the arrows on it point the way the gas goes. If the way you look joins no pipe, it turns to the nearest way that does. The [wrench](Wrench) turns it.
2. **Power it** from an [area air controller](Area-Air-Controller): the pump's block must be in the controller's room, or linked to it with the [multitool](Multitool).
3. **Switch it on** in its window. A new pump is off.

## Using it

Use it to open its window:

| Control or readout | |
|---|---|
| Input, output | Each side's pressure, with an arrow that turns green while gas moves |
| State | Moving gas, At target, Input empty, Input joined to output; with an On/Off switch |
| Target | −100, −10, +10, +100 kPa; 0 to 4,500 kPa; default 101.325 kPa, with a Default button |

## Numbers

| | |
|---|---|
| Rate | Up to 100 L a second, measured at the input. About 4.2 mol/s from gas at 1 atm |
| Ports | Two, 200 L each |
| Power | 20 FE/t while it's on, even when idle at its target |

## Notes

- **A new pump in 1 atm air does nothing:** its default target is already met. Raise the target.
- "Input joined to output" means both sides are one network, through another path.
- Switch it off to save power: an idle pump still draws.
- Breaking it releases the gas in its ports.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. See [Automation](Automation#redstone-setting).
