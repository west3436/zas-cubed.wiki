# Portable pump

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/portable_pump.png" width="96" height="96" align="right" alt="Portable Pump">

A battery-powered floor machine with its own gas store. It fills a room or a tank from the store, or pulls gas into the store, up to a target pressure. No pipes.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/canister.png" width="32" height="32" alt=""><br><sub><a href="Canister">Canister</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pressure_pump.png" width="32" height="32" alt=""><br><sub><a href="Pressure-Pump">Pressure Pump</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/portable_pump.png" width="48" height="48" alt=""><br><b>Portable Pump</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

1. Place it in the room. It faces you.
2. Put a [battery](Batteries) in its battery slot.
3. Optional: put a tank in its tank slot to work on the tank instead of the room.

Without a tank it works on the zone it stands in. In open air it shows "No room". It has no pipe connection, and no controller powers it.

## Using it

Use it with an empty hand to open its window. Shift-click puts a battery or tank in its slot.

| Control or readout | |
|---|---|
| State | Off, No battery, Battery empty, No room, Settling, Moving gas, No gas, At target; with an On/Off switch |
| Mode | **Release**: store → room or tank. **Siphon**: room or tank → store |
| Target | −100, −10, +10, +100 kPa; 0 to 4,500 kPa; default 101.325 kPa |
| Store | The store's pressure, on a bar up to 50 atm |
| Battery slot | With its charge |
| Tank slot | With the tank's pressure, or the room's |

## Numbers

| | |
|---|---|
| Store | 2,000 L. It never fails |
| Rate | Up to 150 L of the source gas per second |
| Power | 20 FE/t (400 FE a second) while it moves gas, from its battery |
| Battery life while pumping | About 250 s on a battery, 2,500 s on a high-capacity one, 5,000 s on a super-capacity one |

## Notes

- **A tank in its slot can fail.** A tank leaks above 30 atm and explodes above 50, so a release target above about 3,000 kPa can blow it up. See [Gas tanks](Gas-Tanks#failure).
- Mined with a pickaxe, it keeps its stored gas. The battery and tank drop separately.
- The [wrench](Wrench) doesn't work on it.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. A comparator reads its store: 15 near 50 atm. See [Automation](Automation#redstone-setting).
