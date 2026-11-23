# Pipe

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="96" height="96" align="right" alt="Pipe">

Carries gas. Connected pipes and the devices on them form one [network](Pipe-Networks) that holds a single, fully mixed gas.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="48" height="48" alt=""><br><b>8 × Pipe</b></td></tr>
</table>

## Placing

- Joins by itself, on all six faces, to anything that connects back: pipes, caps, valve ends, the bottom of a [connector port](Connector-Port), the underside of a [large gas tank](Large-Gas-Tank), devices' pipe faces, and other mods' gas storage blocks.
- **Other mods' pipes and machines join it too,** on any face: to them a pipe is a gas store holding its whole network. What they push in stops at 4,500 kPa, a pump's highest pressure.
- **Mekanism's** pressurized tubes, tanks and machines join it: see [Mekanism](Mekanism#tubes-tanks-and-pipes).
- **Other mods' fluid tanks** of a gas, such as oxygen or steam, join it, and their fluid pipes fill and drain it: see [Fluid gases](Datapack-Fluid-Gases).
- **Open ends leak.** A pipe with fewer than two connections leaks into its block's air. Cap it with a [pipe end cap](Pipe-End-Cap), or end it on a device or a shut valve.
- **Through a station wall:** use a pipe on a [station wall](Station-Walls-and-Glass#pipes-through-walls) and it goes into the wall, which stays sealed. A pipe in a wall never leaks at an open end.
- **In a floor:** use a pipe on a [floor grille](Floor-Grille), or a grille on a placed pipe, and the pipe lies in a full, sealed block that you can walk on and see it through. A pipe in a grille never leaks at an open end.
- **Dye** colours it: use a dye on it, and one dye is used. Pick-block and mining keep the colour. Colours are only for looks: differently coloured pipes still join, so leave a gap between parallel runs.

## Numbers

| | |
|---|---|
| Volume | 70 L per block |
| Open end | Shares 16.3 % of the difference with its block's air each second |
| Bursts | Above 100 atm (10,132.5 kPa) over the air around it. A server can change this, or turn bursting off |
| Leaks | Off. A server can turn leaks on below the burst pressure |

## Notes

- **Bursting:** one segment of the network is destroyed, with no drop, and the network's whole contents pour into its block, with a bang of gas but no explosion. A segment in a station wall or a floor grille leaves that block standing, and the gas pours out beside it.
- **Leaking:** *not in 1.2.0, arrives with the next release.* With `[pipes] leak_kpa` set in the [server config](Server-Configuration#pipes), a network more than that over the air around one of its segments leaks there, with a hiss and a jet of gas. One segment leaks at a time, chosen at random, until the network is back under. It lets out 1 % a second of what would even it out with the air, so the higher the pressure, the faster it leaks. Pipes in a station wall or a floor grille leak into the block beside them, as they burst.
- **Breaking a pipe** releases its share of the network's gas into its block.
- **Gas reacts inside pipes.** Fuel and oxygen hot enough to autoignite burn there.
- **[Wrench](Wrench):** sneak-use removes it, unless the network is more than 2 atm above the air around it.
- Read a network with the [atmos analyzer](Atmos-Analyzer).
