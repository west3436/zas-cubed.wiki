# Area air controller

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/area_air_controller.png" width="96" height="96" align="right" alt="Area Air Controller">

The brain of a room. A wall panel that watches one sealed room's air, runs its [vents](Vent) and [scrubbers](Scrubber), powers its devices, and raises the alarm when the air turns bad.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/electronics.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#electronics">Electronics</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scanning_module.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#scanning-module">Scanning Module</a></sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/area_air_controller.png" width="48" height="48" alt=""><br><b>Area Air Controller</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/subspace_ansible.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#subspace-ansible">Subspace Ansible</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/subspace_transmitter.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#subspace-transmitter">Subspace Transmitter</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

*Shapeless: any arrangement.*

## Setting it up

1. **Place it on a wall inside the room.** It runs the room in front of it. The room becomes a [zone](Zones-and-Pressure) as soon as it's sealed, and stays one while the controller is there.
2. **Give it power.** Put a [generator](Generator), or any other mod's power block, against it. It takes power from all six sides. Or let a [central atmospherics controller](Central-Atmospherics-Controller) power it.
3. **Add devices.** Every [vent](Vent), [scrubber](Scrubber), pump, filter, mixer, [igniter](Igniter), [recharger](Recharger), [water electrolyzer](Water-Electrolyzer), [fire alarm](Fire-Alarm) and [airlock controller](Airlock-Controller) in the room joins by itself. Link devices outside the room with the [multitool](Multitool).

Everything then runs from the controller's power. There are no cables. See [Power](Power).

## Modes

| Mode | Vents | Scrubbers |
|---|---|---|
| **Scrubbing** (default) | Blow up to the target pressure | Take CO₂ and toxic gases |
| **Replacement** | Blow up to the target pressure | Take everything, fast |
| **Panic** | Off | Take everything, fast |
| **Siphon** | Take everything | Take everything |
| **Cycle** | Off | Take everything, fast. Below 5 kPa it switches to Fill |
| **Fill** | Blow up to the target pressure | Off. Switches to Scrubbing at 95 % of the target |
| **Off** | Off | Off |

The target pressure is the middle of the preset's warning range: 101 kPa for Human.

Cycle empties the room and refills it: use it to clear smoke or toxic gas.

## Thermostat

Set a target temperature and the controller holds the room there: its [vents](Vent) heat and its [scrubbers](Scrubber) cool.

- **Off by default.** Switch it on in the Mode tab. It starts at the middle of the preset's warning range for temperature: 293 K for Human. Step it by −10, −1, +1 or +10 K, from 73 to 573 K.
- **Below the target by more than 2 K,** every blowing vent in the room heats, up to a [heater's](Heater) power each, until the room reaches the target.
- **Above the target by more than 2 K,** every running scrubber in the room cools, up to an [air conditioner's](Air-Conditioner) power each, until the room reaches the target.
- Each stops within 0.2 K of the target, a tenth of the band. Between, it waits. The 2 K is `[controller] thermostat_band_k` in the [server config](Server-Configuration#other-sections).
- **Heat costs power** as a heater's or air conditioner's does, on top of the part's own draw, and is paid last: only what is left after every part's own draw. With too little to spare it heats or cools more slowly; it never stops a vent or scrubber.
- Only parts in the room move heat. A linked part in another room doesn't.
- The vent heats its grille's block whether or not gas is moving, so a full room still warms. A vent run by an [airlock controller](Airlock-Controller) doesn't heat.

## Presets and thresholds

Each reading has four bounds: a danger minimum, a warning minimum, a warning maximum and a danger maximum. A bound can be off.

**Human** (the default):

| Reading | Danger below | Warning below | Warning above | Danger above |
|---|---|---|---|---|
| Pressure | 81 kPa | 91 kPa | 111 kPa | 122 kPa |
| Temperature | 243 K | 273 K | 313 K | 343 K |
| O₂ | 16 kPa | 18 kPa | 135 kPa | 140 kPa |
| CO₂ | | | 5 kPa | 10 kPa |
| N₂O | | | 0.5 kPa | 1 kPa |
| CO | | | 0.005 kPa | 0.12 kPa |
| H₂ | | | 1 kPa | 2 kPa |
| CH₄ | | | 1 kPa | 2.5 kPa |
| Any other gas | | | 0.5 kPa | 1 kPa |

**Vacuum:** for rooms meant to be empty. Pressure warns above 1 kPa and is in danger above 5 kPa. No temperature bounds and no O₂ minimum. Its target is 0.5 kPa.

Loading a preset throws away your edits. An edited preset shows "(edited)".

## Alarms

| Level | When | Redstone out |
|---|---|---|
| Normal | All readings in range | 0 |
| Warning | A reading past a warning bound | 7 |
| Danger | A reading past a danger bound, a breach, or a fire alarm going off | 15 |

- The level rises at once. It falls only after 10 seconds of lower readings.
- **At danger, every [firelock](Firelock) the controller covers closes.** It covers firelocks with either side in its room, and any linked to it.
- It plays a sound at warning and at danger.
- Its redstone output goes out on every side, and strongly into the wall behind it. It takes no redstone in.

**A breach** is either: the room opens to outside air below the danger minimum, or the pressure drops 10 kPa or more in one second and ends below the warning minimum. There's no breach alarm under the Vacuum preset.

## The window

Use it to open its window.

The header shows its status, its power ("X / Y FE", red below 15 %), whether the room is sealed, and the mode and preset. With the thermostat on it also shows the target, with ▲ while heating and ▼ while cooling. Notices show for no power, fire, breach and danger.

| Tab | |
|---|---|
| **Air** | A gas bar, then each reading marked ✔ safe, ⚠ warning or ☠ danger |
| **Mode** | The seven modes, the Human and Vacuum presets, and the thermostat: on or off, and its target |
| **Thresholds** | The four bounds for each reading. Click a bound, then step it by −10, −1, −0.1, +0.1, +1, +10, or turn it on or off |
| **Parts** | Every device it runs: where it is, whether it's in the room or linked, and whether it has power. **By another** when an APC, an airlock controller or another area air controller powers it |

A [labelled](Labels) part shows its label in place of its kind, and a labelled central controller its label in place of its position. Hover over either for what it stands in for.

## Power

| | |
|---|---|
| Its own use | 5 FE/t |
| Store | 10,000 FE, or what its devices and thermostat need in a second if that is more |
| Devices | Paid from its store each second: vents, scrubbers, fire alarms and airlock controllers first; pumps, filters and mixers next; igniters, rechargers and electrolyzers last |
| Thermostat | A vent's heat or a scrubber's cooling, on top of that part's own draw: up to 60 FE/t each at full power, from what is left |

If it can't pay one group in full, the groups after it get nothing.

**Powered by another.** It is a backup source of power under SS13 Framework's rules. When another mod's APC powers a device in its room, the area air controller still orders that device but doesn't pay for it. A vent an [airlock controller](Airlock-Controller) runs is the airlock controller's to order and to pay for. Either way its Parts tab shows **By another**, and it asks a central controller only for what it still pays for. When that source goes, it pays for the device again at its next step. See [Power](Power#other-mods-power).

**Two controllers, one device.** When two area air controllers cover the same device, one of them orders it and pays for it: the first to reach it. The other lists it as **By another**, and takes it over within 2 seconds if the first is broken, unloaded, out of power or no longer covers it. A device doesn't go back when the first returns.

**Without power:** it gives no orders and pays nothing, so its devices stop within 2 seconds. Its alarm ends after 10 seconds without power, so a flicker doesn't open the firelocks. It still holds the room as a zone.

## Notes

- Breaking it loses its settings, links and stored power.
- A vent run by an [airlock controller](Airlock-Controller) ignores the area air controller's orders.
