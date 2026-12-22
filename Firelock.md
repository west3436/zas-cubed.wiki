# Firelock

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/firelock.png" width="96" height="96" align="right" alt="Firelock">

An emergency shutter, two blocks tall. It slams shut when its room's alarm reaches danger, and locks while opening it would be dangerous. It needs no power.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/electronics.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#electronics">Electronics</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/firelock.png" width="48" height="48" alt=""><br><b>Firelock</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/plasteel_sheet.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#plasteel-sheet">Plasteel Sheet</a></sub></td></tr>
</table>

## Placing

- **On its own:** place it in a doorway on a solid floor. It faces the way you look, and starts open.
- **On a door:** use the firelock on any vanilla door, [airlock](Airlock) or [large airlock](Large-Airlock) that doesn't have one yet. It fits inside the door. A vanilla door becomes a **Door with Firelock**.

Closed, a firelock is airtight.

## Which alarm closes it

An [area air controller](Area-Air-Controller) covers a firelock if either side of it is in the controller's room, or if it's linked with the [multitool](Multitool). A firelock between two rooms answers both controllers.

## What it does

- **When a covering controller reaches danger,** every open firelock it covers closes.
- **While the alarm lasts,** a firelock opened by hand or crowbar closes again after 5 seconds.
- **When the alarm ends,** firelocks the alarm closed open again. Ones you closed by hand stay shut.
- **If the controller is unloaded** while its alarm is on, the firelock stays shut until the controller is loaded again and clear, or gone. To pass meanwhile, open it by hand, or with a [crowbar](Crowbar) if it's locked: it closes again after 5 seconds. To end it without the controller, break the firelock and place it again.

## Lockdown

A closed firelock **locks** while:

- the pressure across it differs by 25 kPa or more, or
- either side is 50 °C (323 K) or hotter, or 0 °C (273 K) or colder.

A locked firelock won't open by hand. It bangs and says why: "Locked down: critical pressure", "Locked down: critical heat" or "Locked down: freezing". A locked-down firelock the alarm closed waits for the lockdown to end before it reopens.

**Force it** with a [crowbar](Crowbar), which works even when it's locked. Check the far side first.

## Using it

- **Use it:** opens or closes it, unless it's locked.
- **Redstone** never moves a firelock on its own.

### Door with Firelock

- While the firelock is shut, the door stays closed and won't open.
- Using a shut firelock opens only the firelock. Then the door opens as it normally would: by hand, or for an iron door by redstone.
- Redstone works on the door as before, unless the firelock is shut.
- Villagers can't open it.
- Breaking it drops the door and the firelock. That's the only way to take the firelock off.

### Airlock with a firelock

While the firelock is shut, the airlock won't open. Breaking it drops both.
