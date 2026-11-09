# Fire alarm

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/fire_alarm.png" width="96" height="96" align="right" alt="Fire Alarm">

A wall box that goes off when its room is burning or its air gets too hot. It puts its [area air controller](Area-Air-Controller) at danger, which closes the room's [firelocks](Firelock).

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/electronics.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#electronics">Electronics</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scanning_module.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#scanning-module">Scanning Module</a></sub></td><td width="96" height="72" align="center"><sub>Note Block</sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/fire_alarm.png" width="48" height="48" alt=""><br><b>Fire Alarm</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Red Dye</sub></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

1. Place it on a wall in the room.
2. It needs power from an [area air controller](Area-Air-Controller): put it in the controller's room, or link it with the [multitool](Multitool).

## What it does

- **Goes off** when there's fire in its zone, or the air at it is above 473 K (200 °C).
- The controller covering it shows "Fire in this zone", goes to danger, and closes its firelocks.
- It sounds 4 seconds in every 12, audible 32 blocks away. Several alarms ringing play as one.
- When the fire is out and the air cools, it resets with a sound.
- **Without power** it never goes off.

Its look shows its state: unpowered, normal or ringing.

| | |
|---|---|
| Power | 1 FE/t |

No window and no redstone.
