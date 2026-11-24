# Crowbar

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/crowbar.png" width="96" height="96" align="right" alt="Crowbar">

Forces a firelock open or shut, even when it's locked down.

*Not in 1.2.0.* The crowbar is **SS13 Framework**'s item, which ZAS³ includes, so every mod built on the framework shares one: its id is `ss13_framework:crowbar`, where 1.2.0 had `zas_atmos:crowbar`. Worlds from 1.2.0 and earlier keep theirs, in chests and inventories alike. It is listed in SS13 Framework's creative tab, no longer ZAS³'s, and its recipe is unchanged; a datapack overrides it at `data/ss13_framework/recipe/crowbar.json`. What it does to ZAS³'s blocks is still ZAS³'s, and is as below. Another mod's crowbar, an item in `#c:tools/crowbar`, forces firelocks too.

## Recipe

<table>
<tr><td width="96" height="72"></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/crowbar.png" width="48" height="48" alt=""><br><b>Crowbar</b></td></tr>
<tr><td width="96" height="72"></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72"></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72"></td><td width="96" height="72"></td></tr>
</table>

## Using it

Use it on a [firelock](Firelock), a door with a firelock, or an [airlock](Airlock) with a firelock fitted. The firelock toggles with a bang: "You force the firelock open" or "You force the firelock shut".

- It works **even on a locked-down firelock**. A firelock locks down when opening it would be dangerous, so look first: the other side may be vacuum or fire.
- While the room's alarm is at danger, a forced-open firelock closes again after 5 seconds.
- It doesn't open airlocks and doesn't touch bolts. On an airlock without a firelock it does nothing.
