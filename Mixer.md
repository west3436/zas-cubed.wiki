# Mixer

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/mixer.png" width="96" height="96" align="right" alt="Mixer"> <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/mixer_mirrored.png" width="96" height="96" align="right" alt="Mirrored Mixer">

Combines two gas lines at set shares and sends the mix out of the front, up to a target pressure.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/mixer.png" width="48" height="48" alt=""><br><b>Mixer</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

The **mirrored mixer** has its side input on the other side. Convert either into the other in the crafting grid:

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/mixer.png" width="32" height="32" alt=""><br><sub><a href="Mixer">Mixer</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/mixer_mirrored.png" width="48" height="48" alt=""><br><b>Mirrored Mixer</b></td></tr>
</table>

*Shapeless: any arrangement.*

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/mixer_mirrored.png" width="32" height="32" alt=""><br><sub><a href="Mixer">Mirrored Mixer</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/mixer.png" width="48" height="48" alt=""><br><b>Mixer</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

1. **Place it in a pipe line, looking the way the gas should go.** Input 1 is at the back, the output at the front.
2. **Input 2 is on the side:** on your right as you face the way the gas goes, on your left for the mirrored mixer.
3. Power it from an [area air controller](Area-Air-Controller) and switch it on.

## Using it

| Control or readout | |
|---|---|
| Input 1, input 2, output | Each port's pressure |
| State | With an On/Off switch |
| Target | −100, −10, +10, +100 kPa; 0 to 4,500 kPa; default 101.325 kPa, with a Default button |
| Mix | Input 1's share: −10, −1, +1, +10 %; 0 to 100 %; default 50 %, with a Default button. Shown on a split bar |

## Numbers

| | |
|---|---|
| Rate | Up to 100 L a second from each input |
| Ports | Three, 200 L each |
| Power | 20 FE/t while it's on |

## Notes

- **Shares are of the pressure gained,** so at equal temperatures they're shares by moles too. To make air, set 79 % nitrogen on input 1 and 21 % oxygen on input 2.
- If one input can't keep up, both slow together, so the mix stays right.
- An input with a share above 0 that runs dry stops the mixer: "Input empty". An input set to 0 % may be empty.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. See [Automation](Automation#redstone-setting).
