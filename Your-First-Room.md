# Your first room

A room that keeps its own air: an [area air controller](Area-Air-Controller) watching it, a [scrubber](Scrubber) taking out the CO₂, a [vent](Vent) topping up the oxygen, and a [firelock](Firelock) in case of fire.

## 1. Seal the room

Build a room with solid walls, floor and ceiling. Stone works. [Station walls](Station-Walls-and-Glass) also keep the heat in. Use a door or an [airlock](Airlock) for the way in.

Things that let air through: leaves, fences, iron bars, chests at the edge of a wall, and gaps. See [What seals](Zones-and-Pressure#what-seals).

Use an [atmos analyzer](Atmos-Analyzer) on the air inside. It says **Open air**: the room is sealed, but nothing has changed its air yet.

## 2. Add the controller

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/area_air_controller.png" width="32" height="32" alt=""> Place an [area air controller](Area-Air-Controller) on an inside wall.

The room is now a **zone**. The analyzer says "Zone N". In the controller's window, Room says "Sealed: this is its zone". If it says "Open", find the leak.

## 3. Power it

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/generator.png" width="32" height="32" alt=""> Place a [generator](Generator) touching the controller, such as right under it, and put coal in. The controller takes power from it. Every device in the room now runs from the controller, without cables. See [Power](Power).

## 4. Take out the CO₂

Breathing and furnaces turn oxygen into CO₂. A scrubber takes it out.

1. Put a [pipe](Pipe) on the floor. Place a [connector port](Connector-Port) on it, and an empty [canister](Canister) on the port.
2. Run the pipe along the floor. At its end, place a <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scrubber.png" width="32" height="32" alt=""> [scrubber](Scrubber) on top of the pipe, grille up.

The controller starts it by itself, in Scrubbing mode. CO₂ and toxic gases now go into the canister.

## 5. Top up the oxygen

1. **Fill a canister with oxygen.** A [water electrolyzer](Water-Electrolyzer) makes it. A canister mined with a pickaxe keeps its gas, so you can fill it anywhere and carry it in.
2. **Build a second line** like the scrubber's: the oxygen canister on a port, a pipe, and a <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/vent.png" width="32" height="32" alt=""> [vent](Vent) on the pipe's end, grille up.

Keep the vent's pipes separate from the scrubber's, or the vent blows the CO₂ back in.

When the scrubber takes CO₂ out, the room's pressure drops below the controller's target (101 kPa), and the vent blows oxygen in.

The electrolyzer uses 80 FE/t, twice what a generator makes. If it runs off this room's controller, give the controller three generators.

## 6. Guard against fire

- <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/fire_alarm.png" width="32" height="32" alt=""> A [fire alarm](Fire-Alarm) on the wall.
- <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/firelock.png" width="32" height="32" alt=""> A [firelock](Firelock) on the door. Use it on the door to fit it.

When there's fire, the alarm puts the controller at danger, and the firelock slams shut.

## Check it

Open the controller's window. The Air tab marks each reading ✔ safe, ⚠ warning or ☠ danger. The Parts tab lists the scrubber, the vent and the fire alarm.

## Next

- Go outside in vacuum: [Suits and internals](Suits-and-Internals).
- Many rooms: link them to a [central atmospherics controller](Central-Atmospherics-Controller).
- A way out to vacuum: an [airlock controller](Airlock-Controller).
