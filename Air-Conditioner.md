# Air conditioner

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/air_conditioner.png" width="96" height="96" align="right" alt="Air Conditioner">

The [heater](Heater)'s opposite: a battery-powered floor machine that cools the room it stands in down to a setpoint, and never below it. The heat leaves the world.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_laser.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-laser">Micro-Laser</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_laser.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-laser">Micro-Laser</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_laser.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-laser">Micro-Laser</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/air_conditioner.png" width="48" height="48" alt=""><br><b>Air Conditioner</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Snow Block</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. Place it in the room.
2. Put a [battery](Batteries) in its slot.
3. Switch it on and set the setpoint in its window.

## The window

| Control or readout | |
|---|---|
| State | No battery, Battery empty, No room, Cooling (with the watts), At setpoint; with an On/Off switch |
| Room | The room's temperature |
| Setpoint | −10, −1, +1, +10 K; 73 to 293 K; default 293 K (20 °C) |
| Battery | Slot and charge bar |

## Numbers

| | |
|---|---|
| Cooling | Up to 5,000 W |
| Power | 60 FE/t at full power, less below it, from its battery |

Everything else is as for the [heater](Heater).

A sealed room with a running Mekanism Fusion Reactor in it needs two to eight of these to stay under 360 K: see [Mekanism](Mekanism#reactors).

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. A comparator reads its battery. See [Automation](Automation#redstone-setting).
