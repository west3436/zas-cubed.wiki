# Water electrolyzer

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/electrolyzer.png" width="96" height="96" align="right" alt="Water Electrolyzer">

Splits water into oxygen and hydrogen, and pushes each gas into its own pipe. The survival source of O₂.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_glass.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#reinforced-glass-sheet">Reinforced Glass Sheet</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_glass.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#reinforced-glass-sheet">Reinforced Glass Sheet</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/electrolyzer.png" width="48" height="48" alt=""><br><b>Water Electrolyzer</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. **Place it.** Its front faces you.
2. **Pipe the outlets.** Facing its front, **oxygen** comes out of the left side and **hydrogen** out of the right. Gas pipes join only these. A [canister](Canister) on a [connector port](Connector-Port) at the end of each line collects the gas.
3. **Give it water.** Use a water bucket on it, or feed water into its back from another mod's fluid pipe.
4. **Power it** from an [area air controller](Area-Air-Controller): it must be in the controller's room, or linked with the [multitool](Multitool).
5. Switch it on in its window.

## The window

| Control or readout | |
|---|---|
| O₂, H₂ | Each outlet network's pressure |
| State | Making gas, No water, Output full; with an On/Off switch |
| Water | Stored water, up to 4,000 mB |

No settings. The [wrench](Wrench) turns it.

## Numbers

| | |
|---|---|
| Output | 1 mol of O₂ and 2 mol of H₂ a second, at 20 °C |
| Water | 0.036 mB a second: about 7.7 hours per bucket, 31 hours for a full tank |
| Stops | While either outlet network is at 4,500 kPa or more |
| Power | 80 FE/t while it's on, even with no water or a full outlet |

## Notes

- **A full hydrogen line stops oxygen too.** Keep the hydrogen draining, or vent it somewhere safe.
- **Never pipe both outlets into one network:** hydrogen and oxygen make a flammable mix. See [Fire](Fire).
- Mining it loses its water and releases the gas in its ports.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. A comparator reads its water: 15 near 4,000 mB. See [Automation](Automation#redstone-setting).
