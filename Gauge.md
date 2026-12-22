# Gauge

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/gauge.png" width="96" height="96" align="right" alt="Gauge">

A small dial for a pipe, a canister or a [large gas tank](Large-Gas-Tank). Its needle shows a reading at a glance, with no window to open.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Glass Pane</sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/gauge.png" width="48" height="48" alt=""><br><b>Gauge</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Nugget</sub></td></tr>
</table>

*Shapeless: any arrangement.*

## Placing

Place it on any face, as a lever: a side, a top or an underside. It reads what it is on:

| On | It reads |
|---|---|
| A [pipe](Pipe) or any pipe part: end cap, valve, connector port, vent, passive vent, scrubber, radiator pipe, radiator adaptor, heat exchanger, a pipe in a [station wall](Station-Walls-and-Glass#pipes-through-walls) or a [floor grille](Floor-Grille) | That [network](Pipe-Networks) |
| A [pump](Pressure-Pump), [filter](Filter) or [mixer](Mixer) | The port on that face, or the nearest |
| A [canister](Canister) | The canister's gas |
| Either half of a [large gas tank](Large-Gas-Tank) | The tank's gas |

With the gauge in hand, using a canister or a pump places the gauge rather than opening its window.

It won't go on anything else, the [water electrolyzer](Water-Electrolyzer) included. If what it is on goes, it drops. It doesn't seal: air passes round it. A pickaxe mines it.

## Using it

**Use it** to turn it to the next reading; the action bar names it. **Sneak and use it** to turn it back.

| Reading | Scale | Dial |
|---|---|---|
| Pressure, where a new gauge starts | See below | Green, amber, red |
| Temperature | 0 to 1,000 K | Cold blue to hot red |
| A gas's %: oxygen, nitrogen, CO₂, N₂O, CO, hydrogen, methane, water vapour | 0 to 100 % | The gas's colour |

At rest the needle lies flat to the left, and at the top flat to the right.

Pressure uses the [atmos analyzer](Atmos-Analyzer)'s bands for what it is on:

| On | Green to | Amber to | Red to |
|---|---|---|---|
| A pipe network | 5,066 kPa | 10,132.5 kPa (bursts) | 12,666 kPa |
| A canister or a large gas tank | 4,560 kPa | 9,120 kPa (ruptures) | 13,680 kPa (explodes) |

A pipe network's follow the server's `[pipes] burst_kpa`: green to half of it, red to a quarter over it.

For the exact number, use the analyzer on the gauge, or look at it with [Jade](Jade). Both read what it is on.

## Redstone

A comparator reads the needle: 0 at rest, 15 at the top.

A computer reads it and turns it. See [CC: Tweaked](CC-Tweaked#gauge-and-air-sensor).
