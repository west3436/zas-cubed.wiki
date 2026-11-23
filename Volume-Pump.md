# Volume pump

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/volume_pump.png" width="96" height="96" align="right" alt="Volume Pump">

Moves a set volume of gas a second from the pipe behind it to the pipe in front, whatever the pressure in front. It has no target and doesn't stop on its own.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/volume_pump.png" width="48" height="48" alt=""><br><b>Volume Pump</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

As for the [pressure pump](Pressure-Pump): place it in a pipe line looking the way the gas should go, power it from an [area air controller](Area-Air-Controller), and switch it on.

## Using it

| Control or readout | |
|---|---|
| Input, output | Each side's pressure |
| State | Moving gas, Rate is 0, Input empty, Input joined to output; with an On/Off switch |
| Rate | −10, −1, +1, +10 L/s; 0 to 100 L/s; default 100 L/s, shown on a bar |

## Numbers

| | |
|---|---|
| Rate | Up to 100 L a second, measured at the input |
| Ports | Two, 200 L each |
| Power | 20 FE/t while it's on |

## Notes

- **It will drive a pipe line until it bursts,** at 100 atm over the air around the pipe. Use a [pressure pump](Pressure-Pump) where you want a limit.
- A network made only of device ports never bursts.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. See [Automation](Automation#redstone-setting).
