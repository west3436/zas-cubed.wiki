# Batteries

<table>
<tr><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/battery.png" width="48" height="48" alt=""><br><sub><a href="Batteries">Battery</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/high_capacity_battery.png" width="48" height="48" alt=""><br><sub><a href="Batteries">High-Capacity Battery</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/super_capacity_battery.png" width="48" height="48" alt=""><br><sub><a href="Batteries">Super-Capacity Battery</a></sub></td></tr>
</table>

Portable power for the machines that run on their own: the [heater](Heater), [air conditioner](Air-Conditioner), [portable pump](Portable-Pump) and [portable scrubber](Portable-Scrubber).

*Not in 1.2.0.* The batteries come from **SS13 Framework**, which ZAS³ includes, so every mod built on it shares them: a battery charged for ZAS³ runs another such mod's machines too. Their ids are `ss13_framework:battery`, `ss13_framework:high_capacity_battery` and `ss13_framework:super_capacity_battery`, where 1.2.0 had `zas_atmos:` ones. Worlds from 1.2.0 and earlier keep every battery and its charge: one in a chest, a player's inventory, a machine or a recharger loads as the framework's, as full as it was. The recipes, names and capacities are unchanged. They are listed in SS13 Framework's creative tab, no longer ZAS³'s.

| Battery | Holds |
|---|---|
| Battery | 100,000 FE |
| High-Capacity Battery | 1,000,000 FE |
| Super-Capacity Battery | 2,000,000 FE |

The bar under the item and its tooltip show the charge. Batteries are crafted empty; the creative tab has full ones.

## Recipes

### Battery

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/battery.png" width="48" height="48" alt=""><br><b>Battery</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Redstone Dust</sub></td></tr>
</table>

*Shapeless: any arrangement.*

### High-capacity battery

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/advanced_capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#advanced-capacitor">Advanced Capacitor</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/high_capacity_battery.png" width="48" height="48" alt=""><br><b>High-Capacity Battery</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Block of Redstone</sub></td></tr>
</table>

*Shapeless: any arrangement.*

### Super-capacity battery

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/super_capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#super-capacitor">Super Capacitor</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/super_capacity_battery.png" width="48" height="48" alt=""><br><b>Super-Capacity Battery</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Block of Redstone</sub></td></tr>
</table>

*Shapeless: any arrangement.*

## Charging

- On a [recharger](Recharger).
- In any other mod's charger that charges items.

Pack makers can let other mods' batteries into these slots with SS13 Framework's `#ss13_framework:batteries` item tag. `#zas_atmos:batteries` still works: the framework's tag takes in whatever it holds. See [Tags](Datapack-Tags).
