# Canister

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/canister.png" width="96" height="96" align="right" alt="Canister">

A 1,000 L gas bottle. It releases gas into a room, fills [tanks](Gas-Tanks), and stands on a [connector port](Connector-Port) to join a pipe network.

For bulk storage that stays in place, see the [large gas tank](Large-Gas-Tank). A [gauge](Gauge) on a canister shows its pressure at a glance.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Lever</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/canister.png" width="48" height="48" alt=""><br><b>Canister</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72"></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

It's crafted empty. Filled canisters are creative-only: the creative tab has one of each gas, at 45 atm.

| Paint | Gas |
|---|---|
| Blue | Oxygen |
| Red | Nitrogen |
| Black | Carbon dioxide |
| Red with a white stripe | Nitrous oxide |
| Orange | Hydrogen |
| White | Water vapour |
| Brown | Methane |
| Purple | Carbon monoxide |
| Yellow | Empty, by default |

In survival, fill a canister on a [connector port](Connector-Port) through its network: a [water electrolyzer](Water-Electrolyzer) makes O₂ and H₂, a siphoning [vent](Vent) or [scrubber](Scrubber) pulls gas from a room, a [filter](Filter) separates gases and a [pressure pump](Pressure-Pump) raises the pressure.

## Placing

- Its valve faces you.
- It connects only downward, onto a [connector port](Connector-Port). On a pipe or anything else it stays on its own.

## Using it

- **Empty hand:** opens its window.
- **A tank:** fills the tank at once, up to the release pressure, whether the valve is open or not. See [Gas tanks](Gas-Tanks#filling).
- **A dye:** paints it, using one dye. Paint is only for looks.

**The window:**

| Control or readout | |
|---|---|
| Gauge | Green up to 4,560 kPa, amber to 9,120, red to 13,680 |
| Pressure, amount | Pressure turns amber above 4,560 kPa |
| Port | ✔ if attached to a connector port |
| Gases | Each gas's share and moles |
| Valve | Open or Closed. Open, it releases into the room it stands in |
| Release pressure | −100, −10, +10, +100 kPa; 10 to 1,013 kPa; default 101.325 kPa, with a Default button |

## Releasing

With the valve open, each second it releases whichever is less: what brings the room up to the release pressure, or what evens the canister and the room. So a room reaches the target within a few seconds. On a port it releases the whole network's gas, pipes included.

In open air with the valve open, it vents until empty.

## Failure

| Above | |
|---|---|
| 9,120 kPa (90 atm), or air around it hotter than 1,273 K | **Ruptures:** destroyed, gas released |
| 13,680 kPa (135 atm) | **Explodes,** with power (P − 13,680 kPa) ÷ 1,013 kPa, capped at 16 (TNT is 4) |

- A placed canister over a limit fails at once. One carried as an item never fails, but its gas still reacts.
- On a port it feels the network's pressure, so an overfilled line ruptures the canister before any pipe bursts.
- Any explosion that reaches it ruptures it.
- Explosions break blocks only under the [Hardcore preset](Presets).

## Mining

- With a pickaxe it drops with its gas and paint. Mined off a port, it keeps only its share of the network's gas.
- Without a pickaxe, its gas is released. In creative its gas is destroyed.

## Redstone

*Not in 1.2.0.* A comparator reads its pressure: 0 empty, 8 at 4,560 kPa, 15 near 9,120 kPa, where it ruptures. See [Automation](Automation#comparators).
