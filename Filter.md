# Filter

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/filter.png" width="96" height="96" align="right" alt="Filter"> <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/filter_mirrored.png" width="96" height="96" align="right" alt="Mirrored Filter">

Separates gases. Gas enters at the back. The gases you tick leave by the side outlet, and everything else by the front.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scanning_module.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#scanning-module">Scanning Module</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/filter.png" width="48" height="48" alt=""><br><b>Filter</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

The **mirrored filter** has its side outlet on the other side. Convert either into the other in the crafting grid:

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/filter.png" width="32" height="32" alt=""><br><sub><a href="Filter">Filter</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/filter_mirrored.png" width="48" height="48" alt=""><br><b>Mirrored Filter</b></td></tr>
</table>

*Shapeless: any arrangement.*

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/filter_mirrored.png" width="32" height="32" alt=""><br><sub><a href="Filter">Mirrored Filter</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/filter.png" width="48" height="48" alt=""><br><b>Filter</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

1. **Place it in a pipe line, looking the way the gas should go.** Back is the input, front the main output.
2. **The side outlet** is on your right as you face the way the gas goes; on the mirrored filter, on your left. Facing up or down, it's east (west for the mirrored one), and a structure or ship that is turned round takes it round with it. Nothing in game flips it later: craft the other kind.
3. **Pipe all three ports.** Power it from an [area air controller](Area-Air-Controller) and switch it on.

## Using it

| Control or readout | |
|---|---|
| Input, output, filtered | Each port's pressure |
| State | With an On/Off switch |
| Target | −100, −10, +10, +100 kPa; 0 to 4,500 kPa; default 101.325 kPa, with a Default button |
| Gases | Tick boxes: first the tags (Flammable gases, Oxidizers, Toxic gases), then gases. Default: CO₂ and Toxic gases |

The list shows nitrogen, oxygen, the gases in the shipped tags, whatever is in the input line when you open the window, and whatever is already ticked.

## Numbers

| | |
|---|---|
| Rate | Up to 100 L of input a second |
| Ports | Three, 200 L each |
| Power | 20 FE/t while it's on |

## Notes

- **The target applies to both outlets.** When either one reaches it, the whole filter stops ("Filtered at target" or "At target"). Keep both outlets drained, for example into canisters.
- Broken, a mirrored filter drops as a mirrored filter.
- With [Mekanism](Mekanism#what-crosses), a filter is how one gas of a mixture gets into a Mekanism tank: only a nearly pure gas leaves a pipe for one.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. See [Automation](Automation#redstone-setting).
