# Station walls and glass

<table>
<tr><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/station_wall.png" width="48" height="48" alt=""><br><sub><a href="Station-Walls-and-Glass">Station Wall</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_station_wall.png" width="48" height="48" alt=""><br><sub><a href="Station-Walls-and-Glass">Reinforced Station Wall</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_glass_block.png" width="48" height="48" alt=""><br><sub><a href="Station-Walls-and-Glass">Reinforced Glass</a></sub></td></tr>
</table>

Building blocks for rooms that hold their air and their heat. All three are full blocks, so they seal like stone, and **none lets heat through**: a room built of them keeps its temperature whatever is outside.

| Block | Toughness | Mine with | Notes |
|---|---|---|---|
| Station Wall | Like stone | A stone pickaxe or better | |
| Reinforced Station Wall | Like obsidian against blasts | A diamond pickaxe or better | |
| Reinforced Glass | Like obsidian against blasts | A diamond pickaxe or better | See-through. **Never broken by a pressure difference.** Drops itself without Silk Touch |

With the connected-textures mod Fusion installed, neighbouring station walls and reinforced glass join into seamless surfaces.

Ordinary glass can burst when the pressure difference across it is large: see [Airflow](Airflow#breaking-glass). Reinforced glass can't.

## For other mods

*Not in 1.2.0.* The walls are in SS13 Framework's `#ss13_framework:walls` tag, the reinforced ones in `#ss13_framework:reinforced_walls`, and reinforced glass in `#ss13_framework:windows`, so another mod's tools find them. SS13 Framework's **welder**, lit, cuts a station wall apart in about 2 seconds and a reinforced one in about 5, and it drops itself. It doesn't cut glass. Weld without a [softsuit](Softsuit) or [hardsuit](Hardsuit) helmet on and the arc blinds you for a moment.

## Pipes through walls

A [pipe](Pipe) can run through a station wall or a reinforced station wall. The wall stays a sealed full block, so the rooms either side keep their own air.

- **Use a pipe on the wall** to put it in. Sneak and use places the pipe against the wall instead.
- **Use a wall on a placed pipe** to build the wall round it. The pipe keeps its gas, its network and its dye.
- The pipe's end shows on each face it comes out of, in the pipe's dye. The other faces are the wall's own.
- It is a pipe like any other: it joins on all six faces, holds 70 L, takes dye and can burst. **Its open end never leaks**, so a run can end inside a wall.
- It is still the wall: as tough, mined with the same pickaxe, and it lets no heat through. Mining it drops the wall and the pipe, and releases the pipe's share of the gas.
- A [wrench](Wrench), sneak and use, takes the pipe out and leaves the wall. The pipe and its gas come out of the face you click.
- A tool that takes walls apart, such as SS13 Framework's welder, takes the wall away and leaves the bare pipe, in its network with its gas. Only the wall drops. A [floor grille](Floor-Grille) with a pipe in it comes apart the same way for a tool that takes it apart, though the welder doesn't.
- If the pipe bursts, the wall stays and the gas pours out beside it. A pipe [leak](Pipe#notes) comes out beside it too.

Plain pipes only: end caps, valves and radiator pipes don't go into walls, and reinforced glass takes no pipe.

## Recipes

### Station Wall

<table>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/station_wall.png" width="48" height="48" alt=""><br><b>8 × Station Wall</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>White Wool</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

### Reinforced Station Wall

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/station_wall.png" width="32" height="32" alt=""><br><sub><a href="Station-Walls-and-Glass">Station Wall</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_station_wall.png" width="48" height="48" alt=""><br><b>Reinforced Station Wall</b></td></tr>
</table>

*Shapeless: any arrangement.*

### Reinforced Glass

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_glass.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#reinforced-glass-sheet">Reinforced Glass Sheet</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_glass.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#reinforced-glass-sheet">Reinforced Glass Sheet</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/reinforced_glass_block.png" width="48" height="48" alt=""><br><b>Reinforced Glass</b></td></tr>
</table>

*Shapeless: any arrangement.*

The [reinforced glass sheet](Crafting-Components#reinforced-glass-sheet) is a crafting component, not a block.

## Why heat matters

Ordinary blocks pass heat between a room and what lies beyond them. A stone room loses heat to cold surroundings, and a [heater](Heater) has to keep up. Station blocks pass none. See [Heat](Heat).
