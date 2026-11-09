# Tank transfer valve

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/tank_transfer_valve.png" width="96" height="96" align="right" alt="Tank Transfer Valve">

Two [gas tanks](Gas-Tanks) joined by a valve, with a timer. Open the valve and the first tank's gas moves into the second. Pack the second tank too full and it bursts or explodes. Prime the timer and throw it, and it does that somewhere else.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/manual_valve.png" width="32" height="32" alt=""><br><sub><a href="Manual-Valve">Manual Valve</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/timer_assembly.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#timer-assembly">Timer Assembly</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/tank_transfer_valve.png" width="48" height="48" alt=""><br><b>Tank Transfer Valve</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Loading tanks

Load tanks only while the valve is closed:

- Put them in the slots of its window, or shift-click them in.
- Or right-click a tank onto the valve in your inventory. Right-click with an empty cursor to take out the last tank.

## The window

Use it to open its window.

| | |
|---|---|
| Tank 1, Tank 2 | Each tank's slot, name, pressure and temperature. The arrow between them is green while the valve is open |
| Valve | Open or Closed. It opens only with both tanks in |
| Timer | −10, −1, +1, +10 s; 0 to 600 s; Default button (10 s) |
| Start timer | Primes it. Click twice to confirm |

**Opening the valve** moves all of tank 1's gas into tank 2. **Closing it** shares the gas back between them by volume.

Tanks in the valve fail as they would in your inventory. Open the valve on an overfull pair while holding it, and it fails in your hands.

## Priming

"Start timer" needs the valve closed and nothing on your cursor. Priming uses the item: it's thrown forward as a primed valve.

- A primed valve can't be picked up or stopped.
- It ticks every 5 seconds, and every second in the last 30.
- At zero its valve opens. From then on its tanks react and fail each second, as tanks do.
- A tank that ruptures bursts alone. A tank that explodes destroys the valve and releases the other tank.
- If nothing fails, the valve drops as an item after 5 seconds.

## Example

An empty tank filled with O₂ at 1,013 kPa holds about 29 mol. Moved into a 2 L emergency tank, that's far above 50 atm: the emergency tank explodes. See [Gas tanks](Gas-Tanks#failure) for the limits. Explosions break blocks only under the [Hardcore preset](Presets).
