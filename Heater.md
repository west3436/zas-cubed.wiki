# Heater

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/heater.png" width="96" height="96" align="right" alt="Heater">

A battery-powered floor machine that warms the room it stands in up to a setpoint. It never overshoots and never cools.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_laser.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-laser">Micro-Laser</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_laser.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-laser">Micro-Laser</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_laser.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-laser">Micro-Laser</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/heater.png" width="48" height="48" alt=""><br><b>Heater</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. Place it in the room. It faces you.
2. Put a [battery](Batteries) in its slot.
3. Switch it on and set the setpoint in its window.

No pipes, no controller, no multitool link: it works on its own room.

## The window

| Control or readout | |
|---|---|
| State | No battery, Battery empty, No room, Heating (with the watts), At setpoint; with an On/Off switch |
| Room | The room's temperature, or "—" in open air |
| Setpoint | −10, −1, +1, +10 K; 293 to 573 K; default 293.15 K (20 °C) |
| Battery | Slot and charge bar. Shift-click puts a battery in |

## Numbers

| | |
|---|---|
| Heat | Up to 5,000 W |
| Power | 60 FE/t at full heat (1,200 FE a second), less below it, from its battery |
| Battery life at full heat | About 83 s on a battery, 14 min on a high-capacity one, 28 min on a super-capacity one |

## Notes

- **No room:** in open air, or in a paused or unloaded zone, it does nothing.
- **A room losing more than 5 kW** can't be held, such as a stone room open to space. Insulate it with [station walls](Station-Walls-and-Glass), which pass no heat.
- In an airless room it shows At setpoint and does nothing.
- Broken, it drops its battery.

The [air conditioner](Air-Conditioner) does the opposite.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. A comparator reads its battery. See [Automation](Automation#redstone-setting).
