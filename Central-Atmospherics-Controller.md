# Central atmospherics controller

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/central_atmos_controller.png" width="96" height="96" align="right" alt="Central Atmospherics Controller">

A 2 × 2 console for a whole base. It takes over every [area air controller](Area-Air-Controller) in range, powers them all from one big store, lists them, and opens any of their windows from where you stand.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/central_atmos_controller.png" width="48" height="48" alt=""><br><b>Central Atmospherics Controller</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/subspace_ansible.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#subspace-ansible">Subspace Ansible</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/subspace_transmitter.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#subspace-transmitter">Subspace Transmitter</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. **Place it.** It faces you and fills the block above and the two to your right, so those must be free. Breaking any part breaks it all.
2. **Power it.** Put a [generator](Generator) or another mod's power block against any of its four blocks.
3. **Set its range** in its window.

Each second it claims every loaded area air controller in range that no other central has. Range is counted in chunks, sideways only: any height counts.

## The window

| | |
|---|---|
| Status | The worst alarm among its controllers, or no power |
| Power | "X / Y FE", red below 15 % |
| Range | − and + buttons, 1 chunk up to the server's maximum (10 by default) |
| One row per controller | Position, pressure, temperature, alarm, power ⚡ or ✕, priority, and Open |

- *Not in 1.0.0. Arrives with the next release.* A [labelled](Labels) controller shows its label in place of its position. Hover over it for both.
- **Priority** cycles Critical, Normal, Low. When power is short, Critical controllers are paid first.
- **Open** shows that controller's own window, with a Back button. It works while the controller is loaded and running. Otherwise the row says "No contact" with its last readings dimmed.

Lowering the range releases controllers now out of it.

## Power

| | |
|---|---|
| Its own use | 5 FE/t |
| Store | 100,000 FE |

Each second it pays itself first. Each controller then draws from its own neighbours, and the central makes up what's missing: Critical first, then Normal, then Low. Spare power goes into the controllers' stores.

## Chunk loading

It keeps its own chunk and the eight around it loaded. Controllers farther away still need their chunks loaded by players or something else. A server can turn this off.

## Moving a controller to another central

Select the area air controller with the [multitool](Multitool), then use the multitool on the new central. The controller must be in its range. It joins with Normal priority, at the end of the list.

## Notes

- It's gas-tight, and pistons can't move it.
- Breaking it releases all its controllers and its loaded chunks.
- It has no redstone behaviour.
