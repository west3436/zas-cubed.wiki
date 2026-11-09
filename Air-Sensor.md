# Air sensor

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/air_sensor.png" width="96" height="96" align="right" alt="Air Sensor">

A small wall panel that reads the pressure where it is, for an [airlock controller](Airlock-Controller). It's also the airlock's call button. It needs no power.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/electronics.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#electronics">Electronics</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scanning_module.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#scanning-module">Scanning Module</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/ansible_crystal.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#ansible-crystal">Ansible Crystal</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/air_sensor.png" width="48" height="48" alt=""><br><b>Air Sensor</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

Place it on a wall, then link it to an airlock controller's sensor slot with the [multitool](Multitool). An airlock uses three: in the chamber, inside past the inner door, and outside past the outer door.

## Using it

**Press it** (use it) to call the airlock. See [Airlock controller](Airlock-Controller#going-through) for which way it cycles. If it isn't linked, or the cycle is refused, it buzzes.

## Its light

| Light | When |
|---|---|
| Cycling | Its airlock is cycling |
| Alert | The pressure is below 81 or above 122 kPa |
| Standby | Otherwise |
