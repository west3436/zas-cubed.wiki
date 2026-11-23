# Portable scrubber

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/portable_scrubber.png" width="96" height="96" align="right" alt="Portable Scrubber">

A battery-powered floor machine that pulls CO₂, carbon monoxide and nitrous oxide out of a room, or a tank, into its own store. No pipes.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/canister.png" width="32" height="32" alt=""><br><sub><a href="Canister">Canister</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scrubber.png" width="32" height="32" alt=""><br><sub><a href="Scrubber">Scrubber</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/portable_scrubber.png" width="48" height="48" alt=""><br><b>Portable Scrubber</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

1. Place it in the room.
2. Put a [battery](Batteries) in its slot.
3. Switch it on in its window.

Put a tank in its tank slot to scrub the tank instead. It has no pipe connection, and no controller powers it.

## Using it

Its window is the [portable pump](Portable-Pump)'s without Mode or Target: a state line with an On/Off switch, the store, the battery slot and the tank slot. The gases it takes are fixed: CO₂ and the toxic gases.

## Numbers

| | |
|---|---|
| Store | 2,000 L. Stops at 50 atm, showing "Store full" |
| Rate | Samples 2,500 L of air a second, taking at most the moles in 150 L |
| Power | 15 FE/t (300 FE a second) while it moves gas, from its battery |

## Notes

- **Its store has no outlet.** Mining it keeps the gas in the item, so a full scrubber stays full. For lasting scrubbing, use a piped [scrubber](Scrubber).
- The [wrench](Wrench) doesn't work on it.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. A comparator reads its store: 15 near 50 atm. See [Automation](Automation#redstone-setting).
