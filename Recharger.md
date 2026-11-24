# Recharger

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/recharger.png" width="96" height="96" align="right" alt="Recharger">

A floor plate that charges one [battery](Batteries) from an [area air controller](Area-Air-Controller)'s power.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scanning_module.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#scanning-module">Scanning Module</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/recharger.png" width="48" height="48" alt=""><br><b>Recharger</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

Place it in a controller's room, or link it with the [multitool](Multitool).

## Using it

- **Use it with a battery** to put the battery in. If one's already there, they swap.
- **Use it with anything else** to take the battery out.
- A gauge on it shows the charge in four steps.

No window, no hoppers. Breaking it drops the battery.

## Numbers

| | |
|---|---|
| Power | 40 FE/t, only while the battery has room |
| Charges at | 28 FE/t |
| Time to fill from empty | Battery about 3 min. High-capacity about 30 min. Super-capacity about 1 hour |

It's last in line for power: when the controller runs short, it stops first.

*Not in 1.2.0.* It charges SS13 Framework's [batteries](Batteries), and those of any other mod in the `#ss13_framework:batteries` tag. Another mod's APC can power it in place of the controller, on its equipment channel: see [Power](Power#other-mods-power).

## Redstone

*Not in 1.2.0.* A comparator reads its battery's charge: 0 with none. See [Automation](Automation#comparators).
