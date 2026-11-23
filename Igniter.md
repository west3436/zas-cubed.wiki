# Igniter

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/igniter.png" width="96" height="96" align="right" alt="Igniter">

A floor plate that sparks while it has a redstone signal and power. It lights a flammable gas mixture in its block or the blocks around it.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/igniter_assembly.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#igniter-assembly">Igniter Assembly</a></sub></td><td width="96" height="72" align="center"><sub>Heavy Weighted Pressure Plate</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/igniter.png" width="48" height="48" alt=""><br><b>Igniter</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

1. Place it on the floor of the room whose gas it should light.
2. Power it from an [area air controller](Area-Air-Controller): it must be in the controller's room, or linked with the [multitool](Multitool).
3. Give it a redstone signal from any side.

## Using it

- With a signal, it clicks and draws power. It sparks at its next step once the power is paid, a second or two later, and again every 3 seconds.
- With a signal but no power, it clicks but doesn't spark.
- Losing the signal stops it at once.
- It lights only a mixture that can burn: see [Fire](Fire#gas-fires).
- Linked to a [gas turbine](Gas-Turbine)'s controller, it also sparks when the controller says so, with no signal or power.

## Numbers

| | |
|---|---|
| Power | 20 FE/t while it has a signal |

No window, no facing.
