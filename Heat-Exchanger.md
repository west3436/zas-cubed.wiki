# Heat exchanger

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/heat_exchanger.png" width="96" height="96" align="right" alt="Heat Exchanger">

Works in pairs. Two exchangers placed box to box move heat between two separate networks without mixing their gas.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/heat_exchanger.png" width="48" height="48" alt=""><br><b>2 × Heat Exchanger</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/radiator_pipe.png" width="32" height="32" alt=""><br><sub><a href="Radiator-Pipe">Radiator Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td></tr>
<tr><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td></tr>
</table>

## Setting it up

1. Place the first exchanger. Its pipe faces the block you click, and its box is on the opposite face.
2. Place the second against the first one's box. It faces back and pairs with it.
3. Pipe each one to a different network.

## How it works

- Each second, the pair moves heat toward an even temperature. Each side's pull is its share, by volume, of its network's heat capacity, so a large network changes slowly.
- Two exchangers on the same network, or with an empty side, move nothing.
- **Colour:** the coil glows by gas temperature, from frost blue at 213 K or colder, through copper at 293 K, to yellow-white at 1,773 K or hotter. An empty network shows copper.

## Numbers

| | |
|---|---|
| Volume | 200 L |
| Bursts | Never |

The [wrench](Wrench) turns or removes it. Breaking one releases its share of gas.
