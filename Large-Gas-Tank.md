# Large gas tank

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/large_gas_tank.png" width="96" height="96" align="right" alt="Large Gas Tank">

A fixed 10,000 L gas store standing upright, one block wide and two high: ten [canisters](Canister)' worth on a [pipe network](Pipe-Networks).

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/large_gas_tank.png" width="48" height="48" alt=""><br><b>Large Gas Tank</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td width="96" height="72"></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td></tr>
</table>

## Placing

- It stands on the block you place it on and needs the block above free. It looks the same from every side.
- The arrows on its lower half point down at its pipe.
- A [pipe](Pipe) joins it **from below only**. A [connector port](Connector-Port) under it joins it too, as it does a canister.
- It doesn't seal: the room's air passes round it, as round a canister.

## Using it

It has no pump, no valve, no release and no window. It is part of the network its pipe joins and holds its share of that network's gas, by volume: it fills as the network's pressure rises and gives gas back as it falls.

- **To fill it higher than the line,** put a [pressure pump](Pressure-Pump) on its pipe, pointing at the tank. A pump goes up to 4,500 kPa.
- **To shut it off,** put a [valve](Manual-Valve) on its pipe.
- **To read it,** use the [atmos analyzer](Atmos-Analyzer) on either half, look at it with [Jade](Jade), or put a [gauge](Gauge) on it.

## Colour

It is grey. **Use a dye on either half** to colour the whole tank, as with a [pipe](Pipe); one dye is used. Pick-block and mining keep the colour. Colours are only for looks.

## Numbers

| | |
|---|---|
| Volume | 10,000 L |
| Pipe face | Under it |
| Ruptures | Above 9,120 kPa |

## Failure

It is rated as a [canister](Canister#failure) is:

| Above | |
|---|---|
| 9,120 kPa (90 atm), or air around it hotter than 1,273 K | **Ruptures:** destroyed, gas released |
| 13,680 kPa (135 atm) | **Explodes,** with power (P − 13,680 kPa) ÷ 1,013 kPa, capped at 16 (TNT is 4) |

- It feels its network's pressure, so an overfilled line ruptures the tank before any pipe bursts.
- Any explosion that reaches either half ruptures it.
- A failed tank leaves nothing behind.
- Explosions break blocks only under the [Hardcore preset](Presets).

## Taking it down

- **[Wrench](Wrench):** sneak and use takes it down, by either half. The wrench refuses while the tank holds more than 2 atm over the room.
- **Pickaxe:** it drops as an item, and its gas pours into the room at once. Empty it first.
- **Without a pickaxe,** it drops nothing.
- The item never holds gas. To move gas, use a [canister](Canister).

## Notes

- Both halves go together: breaking one breaks the other.
- Pistons don't move it.
- With [Mekanism](Mekanism#tubes-tanks-and-pipes), a pressurized tube under it connects to it, as a pipe does.

## Redstone

*Not in 1.2.0.* A comparator at either half reads its pressure: 0 empty, 8 at 4,560 kPa, 15 near 9,120 kPa, where it ruptures. See [Automation](Automation#comparators).
