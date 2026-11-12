# Gas tanks

<table>
<tr><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/empty_tank.png" width="48" height="48" alt=""><br><sub><a href="Gas-Tanks">Empty Tank</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/oxygen_tank.png" width="48" height="48" alt=""><br><sub><a href="Gas-Tanks">Oxygen Tank</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/air_tank.png" width="48" height="48" alt=""><br><sub><a href="Gas-Tanks">Air Tank</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/emergency_oxygen_tank.png" width="48" height="48" alt=""><br><sub><a href="Gas-Tanks">Emergency Oxygen Tank</a></sub></td></tr>
</table>

Portable gas to breathe from. A tank holds a real gas mixture and delivers it at an **output pressure** you set. With [internals](Suits-and-Internals) on and a mask or helmet, you breathe the tank instead of the room.

With [Curios or Accessories](Curios-and-Accessories) installed, a tank also works from the back or belt slot.

## The tanks

| Tank | Volume | New | Default output | Lasts at default output |
|---|---|---|---|---|
| Empty Tank | 70 L | Empty. Called "Gas Tank" once it holds gas | 21.3 kPa | Depends on the fill |
| Oxygen Tank | 70 L | O₂ at about 609 kPa | 21.3 kPa | About 8.6 hours |
| Air Tank | 70 L | Air at 6 atm (608 kPa) | 101.3 kPa | About 93 minutes |
| Emergency Oxygen Tank | 2 L | Crafted empty | 21.3 kPa | About 7 minutes at 3 atm of O₂ |

Only the empty and emergency tanks are crafted. **The Oxygen Tank and Air Tank are what a 70 L tank becomes when you fill it:**

- 95 % O₂ or more: Oxygen Tank.
- N₂ and O₂ making up 98 % or more, with 19 to 23 % O₂: Air Tank.
- Anything else: Gas Tank.

The emergency tank stays an emergency tank. The creative tab has filled versions of every tank.

## Recipes

### Empty tank

<table>
<tr><td width="96" height="72" align="center"><sub>Lever</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/empty_tank.png" width="48" height="48" alt=""><br><b>Empty Tank</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

### Emergency oxygen tank

<table>
<tr><td width="96" height="72" align="center"><sub>Lever</sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/emergency_oxygen_tank.png" width="48" height="48" alt=""><br><b>Emergency Oxygen Tank</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

## Filling

1. Fill a [canister](Canister), for example from a [water electrolyzer](Water-Electrolyzer).
2. Set the canister's release pressure to the pressure you want in the tank.
3. **Use the tank on the canister.** It fills at once: "Tank refilled".

The tank fills to the canister's release pressure (10 to 1,013 kPa), and never above the canister's own pressure. Tanks fill at 20 °C.

## How long it lasts

Each second you breathe 0.0625 L of tank gas at its output pressure. Everything in the tank above the output pressure is usable.

| Tank and fill | Output | Lasts |
|---|---|---|
| Empty tank filled with O₂ at 101.3 kPa | 21.3 kPa | About 70 minutes |
| Empty tank filled with O₂ at 1,013 kPa | 21.3 kPa | About 14.5 hours |
| Emergency tank, O₂ at 1,013 kPa | 21.3 kPa | About 25 minutes |
| Air tank at 1,013 kPa | 101.3 kPa | About 2.8 hours |

A "tank low" sound plays with 60 seconds left.

## The tank window

Use a tank on nothing to open its window.

| | |
|---|---|
| Gauge | Pressure, with the leak, rupture and explode bands |
| Pressure | Red above the leak pressure |
| Temperature, gas bar | What's in it |
| Output | −10, −1, +1, +10 kPa; 0 to 304 kPa; "Closed" at 0. Default button |

### Setting the output

**Oxygen tanks:** 21.3 kPa of pure O₂ is a full breath of oxygen. Leave it there.

**Air tanks:** air is only a fifth oxygen, so it needs about 101 kPa. **An emergency tank or empty tank filled with air** starts at 21.3 kPa, which gives you only about 4.5 kPa of O₂: you'll suffocate. Raise its output to about 101 kPa.

## Failure

Overfilled tanks fail. They're checked each second.

| Above | What happens |
|---|---|
| 30 atm (3,040 kPa) | **Leaks:** loses up to 10 % a tick until it's back to 30 atm, with a hiss and jets of gas |
| 40 atm (4,053 kPa) | **Ruptures:** the tank is destroyed and its gas released |
| 50 atm (5,066 kPa) | **Explodes:** the stronger the more it's over. It hurts whoever carries it. It breaks blocks only under the Hardcore preset |

Canister fills stop at 1,013 kPa, far below these. The usual way to overfill a tank is a [tank transfer valve](Tank-Transfer-Valve).

Tanks react and fail only where they tick: in your inventory, armour, offhand or suit tank slot, on the ground, in a [tank transfer valve](Tank-Transfer-Valve) whether held, dropped or placed, or in a portable machine's slot. A tank in a chest, a [tank holder](Tank-Holder) or an item frame stays as it is.
