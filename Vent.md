# Vent

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/vent.png" width="96" height="96" align="right" alt="Vent">

Blows gas from its pipe network into the room in front of its grille, or siphons the room into the pipes. The room's [area air controller](Area-Air-Controller) runs it.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><sub>Iron Bars</sub></td><td width="96" height="72" align="center"><sub>Iron Bars</sub></td><td width="96" height="72" align="center"><sub>Iron Bars</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/vent.png" width="48" height="48" alt=""><br><b>Vent</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. **Place it with its grille facing into the room.** The grille faces you as you place it. Pipe joins only its back.
2. **Pipe a gas supply to its back,** such as a [canister](Canister) on a [connector port](Connector-Port).
3. **Power it** from an [area air controller](Area-Air-Controller): the block in front of the grille must be in the controller's room, or the vent linked to the controller with the [multitool](Multitool).

**The controller runs the vent.** Every second it sets the vent's mode and pressure bounds from its own mode, and the vent's window is then locked. You set the controller, not the vent. An [airlock controller](Airlock-Controller) can run a vent instead.

## How it moves gas

A vent has two pressure bounds: **external** (the room) and **internal** (its pipes).

| Mode | Moves gas while |
|---|---|
| Blowing | The room is below the external bound **and** the pipes are above the internal bound |
| Siphoning | The room is above the external bound **and** the pipes are below the internal bound |

Each second it moves the least of: what reaches the room's bound, what reaches the pipes' bound, and half the moles in 400 L of the gas it's taking from (about 8.3 mol/s at 1 atm).

**What a controller orders:**

| Controller mode | Vent |
|---|---|
| Scrubbing, Replacement, Fill | Blows up to the preset's target pressure |
| Siphon | Siphons the room down to 0 |
| Panic, Cycle, Off | Off |

## Heating

*Not in 1.2.0. Arrives with the next release.*

A vent has a heater built in. While its controller's [thermostat](Area-Air-Controller#thermostat) is heating and the vent is blowing, it heats the block in front of its grille, up to a [heater's](Heater) power (5,000 W), for a heater's power draw on top of its own. It heats whether or not gas is moving. It has no thermostat of its own.

## The window

Use it to open its window. Under a controller, every control is greyed and a notice names the controller.

| Control or readout | |
|---|---|
| Mode | Off, Blowing, Siphoning |
| State | Moving gas, Settling, Network empty, Room empty, At internal bound, At external bound |
| Network | The pipes' pressure |
| ▲ W | The heat it adds, while heating |
| External bound | −100, −10, +10, +100 kPa; 0 to 5,066 kPa; default 101.325 kPa, with a Default button |
| Internal bound | The same; default 0 kPa |

## Numbers

| | |
|---|---|
| Volume in its network | 400 L |
| Power | 10 FE/t whenever its mode isn't Off, even when idle at a bound. Heating adds up to 60 FE/t |

## Notes

- **After loading,** a vent waits a few seconds and then acts only once its room reads the same twice ("Settling").
- **Facing open air,** it blows into or siphons from the open air.
- **Blowing into space** empties its network.
- A vent no controller covers can be set by hand, but has no power.

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. Under an area air controller's orders it runs only if both let it. See [Automation](Automation#redstone-setting).
