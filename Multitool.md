# Multitool

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/multitool.png" width="96" height="96" align="right" alt="Multitool">

Links parts to controllers by hand. Use it when a part isn't in the controller's room, such as a vent in a pipe-fed closet, or to wire up an airlock.

*Not in 1.2.0.* The multitool is **SS13 Framework**'s item, which ZAS³ includes, so every mod built on the framework shares one: its id is `ss13_framework:multitool`, where 1.2.0 had `zas_atmos:multitool`. Worlds from 1.2.0 and earlier keep theirs, in chests and inventories alike, and a multitool keeps the controller it had selected. It is listed in SS13 Framework's creative tab, no longer ZAS³'s, and its recipe is unchanged; a datapack overrides it at `data/ss13_framework/recipe/multitool.json`. What it does to ZAS³'s blocks is still ZAS³'s, and is as below. Other mods' blocks can take part in its links too.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/ansible_crystal.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#ansible-crystal">Ansible Crystal</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/multitool.png" width="48" height="48" alt=""><br><b>Multitool</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Linking parts to an area air controller

1. **Use** the multitool on an [area air controller](Area-Air-Controller) to select it.
2. **Use** it on each part to link it. Use a linked part again to unlink it.
3. **Sneak and use it on nothing** to clear the selection: "Cleared the multitool's buffer".

Parts you can link: [vent](Vent), [scrubber](Scrubber), [pressure pump](Pressure-Pump), [volume pump](Volume-Pump), [filter](Filter), [mixer](Mixer), [igniter](Igniter), [recharger](Recharger), [water electrolyzer](Water-Electrolyzer), [fire alarm](Fire-Alarm) and [firelock](Firelock).

- Use it on an [airlock](Airlock) or a door with a firelock fitted to link that firelock.
- To link an [airlock controller](Airlock-Controller), **sneak and use** it. A plain use selects it instead.

There's no distance limit. Links are saved and survive restarts. The controller's Parts tab lists every part it runs, and whether it's there by zone or by link.

The multitool's tooltip shows what it has selected, as **Buffer:** and the position and dimension.

## Linking an airlock

1. **Use** the multitool on an [airlock controller](Airlock-Controller) to select it.
2. **Use** it on each [airlock](Airlock) (either half), [air sensor](Air-Sensor) and [vent](Vent) to link it to a slot. Use it again to unlink.

The airlock controller guesses which door is inner and which outer. To put a part in a particular slot, use the multitool on the selected controller to open its window, and click that slot's button first. See [Airlock controller](Airlock-Controller#linking-its-parts).

## Linking a gas turbine

1. **Use** the multitool on a turbine controller to select it.
2. **Use** it on the turbine, the compressor and the [igniter](Igniter). Use one again to unlink it.

One of each. See [Gas turbine](Gas-Turbine#linking).

## Moving a controller to another central

Select an area air controller, then use the multitool on any block of a [central atmospherics controller](Central-Atmospherics-Controller). The area air controller must be loaded and in that central's range.

## When there's nothing to link

The multitool only acts where it has something to do. Anywhere else, the block reacts as it would to an empty hand: a part's window opens, a sensor is pressed, a door opens or closes, a recharger hands back its battery.

- **No controller selected:** using it on a part opens the part's window.
- **The controller already selected:** using it on that controller opens its window.

A sneak-click never reaches the block. It tells you why the multitool can't act, such as "Select something to link to first", "No firelock fitted" on an airlock without one, or what the selected controller links, such as "Links powered devices and firelocks".

A part or controller with a [label](Labels) is named by it: "Linked Supply north to the area air controller Bridge". One without is named by its position, as before.

All messages show above the hotbar.
