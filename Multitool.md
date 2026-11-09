# Multitool

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/multitool.png" width="96" height="96" align="right" alt="Multitool">

Links parts to controllers by hand. Use it when a part isn't in the controller's room, such as a vent in a pipe-fed closet, or to wire up an airlock.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/ansible_crystal.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#ansible-crystal">Ansible Crystal</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/multitool.png" width="48" height="48" alt=""><br><b>Multitool</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Linking parts to an area air controller

1. **Use** the multitool on an [area air controller](Area-Air-Controller) to select it.
2. **Sneak and use** it on each part to link it. Sneak-use a linked part again to unlink it.
3. **Sneak and use it on nothing** to clear the selection.

Parts you can link: [vent](Vent), [scrubber](Scrubber), [pressure pump](Pressure-Pump), [volume pump](Volume-Pump), [filter](Filter), [mixer](Mixer), [igniter](Igniter), [recharger](Recharger), [water electrolyzer](Water-Electrolyzer), [fire alarm](Fire-Alarm), [airlock controller](Airlock-Controller) and [firelock](Firelock).

- Sneak-use an [airlock](Airlock) to link the firelock fitted to it. With none fitted, it says "No firelock fitted".
- Sneak-use a door with a firelock to link its firelock.
- A plain use on a part with a window opens the window instead. That's why linking needs sneaking.

There's no distance limit. Links are saved and survive restarts. The controller's Parts tab lists every part it runs, and whether it's there by zone or by link.

## Linking an airlock

1. **Use** the multitool on an [airlock controller](Airlock-Controller) to select it.
2. **Sneak and use** it on each [airlock](Airlock) (either half), [air sensor](Air-Sensor) and [vent](Vent) to link it to a slot. Sneak-use again to unlink.

The airlock controller guesses which door is inner and which outer. To put a part in a particular slot, click that slot's button in the controller's window first. See [Airlock controller](Airlock-Controller#linking-its-parts).

To power the airlock controller from an area air controller, select the area air controller and sneak-use the airlock controller. A plain use would select it instead.

## Moving a controller to another central

Select an area air controller, then use the multitool on any block of a [central atmospherics controller](Central-Atmospherics-Controller). The area air controller must be loaded and in that central's range.

All messages show above the hotbar.
