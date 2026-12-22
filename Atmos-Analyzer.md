# Atmos analyzer

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/atmos_analyzer.png" width="96" height="96" align="right" alt="Atmos Analyzer">

A handheld scanner. It reads the gas in the air, a pipe, a canister or a tank: pressure, temperature and every gas in it.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scanning_module.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#scanning-module">Scanning Module</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/atmos_analyzer.png" width="48" height="48" alt=""><br><b>Atmos Analyzer</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

*Shapeless: any arrangement.*

## Using it

| Use it on | It reads |
|---|---|
| Nothing (the air) | The air at your eyes. The reading follows you as you move |
| A pipe | That pipe's network |
| A pump, filter or mixer | The network of the port you clicked, or the nearest port |
| A canister, or either half of a large gas tank | Its gas |
| A [gauge](Gauge) | What the gauge is on, as the gauge reads it |
| Another mod's tank or machine that holds gas, such as a [Mekanism](Mekanism#tanks-and-machines) chemical tank | What it holds |
| Any other block | The air in the block in front of the face you clicked |
| Anything, with a gas tank in your other hand | The tank. The window opens on its Tank tab |

Outside a zone, in a place another mod keeps breathable, such as an [Ad Astra](Ad-Astra#oxygen-distributors) oxygen distributor's area, it reads that air, as the HUD does.

The window closes if you walk more than 4 blocks beyond your reach from what it reads.

**Just holding it** shows the [HUD](HUD-and-Sounds) with all four readings (pressure, oxygen, temperature, toxins), even when they're safe.

## The window

| | |
|---|---|
| Gauge | A dial with the target's safe range and its danger bands |
| Target | Where it reads, as `x, y, z` where the world shows the block (on a [Sable](Sable) structure, where the structure is), then "Zone N", "Zone N, paused", "Open air", "Local air" or "Unresolved". "Local air" is another mod's air for the place. See [Zones and pressure](Zones-and-Pressure) |
| Pressure, Temperature | In the units you chose in the [client config](Client-Configuration) |
| Gas bar | Each gas's share of the mixture, in colour |
| Gas list | Each gas's share and partial pressure. A trace, under 0.1 % or under 0.1 of your pressure unit, has two significant figures: `0.00089%`, `0.00091 kPa` |

It updates 4 times a second.

### Colours for air

| | Amber | Red |
|---|---|---|
| Pressure | Below 50 or above 325 kPa | Below 20 or 550 kPa and up |
| Temperature | Outside 240 to 340 K | Outside 220 to 360 K |

The temperatures follow the server's [comfort band](Server-Configuration): red outside it, amber within 20 K of its ends.

### Gauge bands for containers

| Target | Leaks | Ruptures | Explodes |
|---|---|---|---|
| Pipe network | 5,066 kPa | 10,132.5 kPa | 12,666 kPa |
| Canister, large gas tank | 4,560 kPa | 9,120 kPa | 13,680 kPa |
| Gas tank | 30 atm | 40 atm | 50 atm |

A pipe network's follow the server's `[pipes] burst_kpa`: half of it, all of it and a quarter over it.

Another mod's tank has no bands: its dial runs to one atmosphere, which is a full Mekanism tank.

With [Jade](Jade) installed, looking at a pipe, canister or device shows its pressure, temperature and gases. The air still needs the analyzer.

Gases are invisible. The analyzer is how you see them.
