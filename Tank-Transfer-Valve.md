# Tank transfer valve

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/tank_transfer_valve.png" width="96" height="96" align="right" alt="Tank Transfer Valve">

Two [gas tanks](Gas-Tanks) joined by a valve, with a timer or a [trigger](#triggers). Open the valve and the first tank's gas moves into the second. Pack the second tank too full and it bursts or explodes. Prime the timer, and it does that later: thrown from your hand, or where it stands on the ground.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/manual_valve.png" width="32" height="32" alt=""><br><sub><a href="Manual-Valve">Manual Valve</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/timer_assembly.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#timer-assembly">Timer Assembly</a></sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/tank_transfer_valve.png" width="48" height="48" alt=""><br><b>Tank Transfer Valve</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Loading tanks

Load tanks only while the valve is closed:

- Put them in the slots of its window, or shift-click them in.
- Or right-click a tank onto the valve in your inventory. Right-click with an empty cursor to take out the last tank.
- Or use a tank on a placed valve. It goes in the first free place.

## Placing it

**Sneak and use** it on a block to place it, with its tanks, valve and timer. A plain use opens its window, as in your hand.

| | |
|---|---|
| Use a tank on it | Fits the tank in the first free place. Nothing happens if both places are full or the valve is open |
| Use it with an empty hand | Opens its window |
| Break it | Breaks at once by hand, and drops as the item with its tanks, valve and timer |
| Redstone | Does nothing |

- It faces you as you place it, and shows its tanks and whether its valve is open.
- It needs nothing under it. A piston breaks it, and it drops.
- An explosion from elsewhere drops it whole. If one of its own tanks explodes, nothing is left.
- Its window is shared: everyone who opens it sees the same tanks. It closes if you walk out of reach or the valve is broken.

## The window

Use it to open its window.

| | |
|---|---|
| Tank 1, Tank 2 | Each tank's slot, name, pressure and temperature. The arrow between them is green while the valve is open |
| Valve | Open or Closed. It opens only with both tanks in |
| Trigger slot | Right of the tanks: a [remote signaler](Remote-Signaler) or [proximity sensor](Proximity-Sensor) in place of the timer |
| Timer | −10, −1, +1, +10 s; 0 to 600 s; Default button (10 s). With a signaler: its frequency and code. With a sensor: its range, −1, +1 |
| Start timer | Primes it. Click twice to confirm. **Arm** with a trigger fitted |

**Opening the valve** moves all of tank 1's gas into tank 2. **Closing it** shares the gas back between them by volume.

Tanks in the valve fail as they would in your inventory, whether you hold it or it's placed. Open the valve on an overfull pair while holding it, and it fails in your hands.

## Priming

"Start timer" needs the valve closed and nothing on your cursor.

- **From your hand,** priming uses the item: it's thrown forward as a primed valve.
- **Placed,** it primes where it stands, facing the same way.

Then:

- A primed valve can't be picked up or stopped.
- It ticks every 5 seconds, and every second in the last 30.
- At zero its valve opens. From then on its tanks react and fail each second, as tanks do.
- A tank that ruptures bursts alone. A tank that explodes destroys the valve and releases the other tank.
- If nothing fails, the valve drops as an item after 5 seconds.

## Triggers

*Not in 1.2.0. Arrives with the next release.*

Fit a [remote signaler](Remote-Signaler) or a [proximity sensor](Proximity-Sensor) in place of the timer, one at a time: in the trigger slot of its window, by shift-click, by right-clicking it onto the valve in your inventory, or by using it on a placed valve. Take it off and the timer is back, set as it was.

Arm the valve as you would start its timer. It then waits, however long it takes:

- **Signaler:** a signaler on the same frequency and code, within 128 blocks, opens it.
- **Proximity sensor:** after 5 seconds, anything living within its range opens it.

The trigger stays with the valve when you place it, break it, arm it and when it drops again. Redstone still does nothing.

## Example

An empty tank filled with O₂ at 1,013 kPa holds about 29 mol. Moved into a 2 L emergency tank, that's far above 50 atm: the emergency tank explodes. See [Gas tanks](Gas-Tanks#failure) for the limits. Explosions break blocks only under the [Hardcore preset](Presets).
