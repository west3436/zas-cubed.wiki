# Scrubber

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scrubber.png" width="96" height="96" align="right" alt="Scrubber">

Pulls unwanted gases out of the room in front of its grille into its pipe network. The room's [area air controller](Area-Air-Controller) runs it.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><sub>Iron Bars</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scanning_module.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#scanning-module">Scanning Module</a></sub></td><td width="96" height="72" align="center"><sub>Iron Bars</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/scrubber.png" width="48" height="48" alt=""><br><b>Scrubber</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

## Setting it up

1. **Place it with its grille facing into the room.** Pipe joins only its back.
2. **Pipe its back somewhere the gas can go,** such as a [canister](Canister) on a [connector port](Connector-Port). It stops when its network is full.
3. **Power it** from an [area air controller](Area-Air-Controller): the block in front of the grille must be in the controller's room, or the scrubber linked with the [multitool](Multitool).

The controller sets its mode every second and locks its window.

## Modes

| Mode | Takes | Air sampled per second | Power |
|---|---|---|---|
| Scrubbing | Only the chosen gases; the rest stays in the room | 500 L | 15 FE/t |
| Siphoning | Everything | 500 L | 15 FE/t |
| Panic | Everything | 1,000 L | 30 FE/t |

A controller in Scrubbing mode always has it take **CO₂ and the toxic gases** (carbon monoxide and nitrous oxide, and with [Mekanism](Mekanism#toxic-gases) also chlorine, hydrogen chloride and sulfur dioxide). To pull other gases from a room, siphon with a [vent](Vent) or scrubber into a [filter](Filter).

## Cooling

*Not in 1.2.0. Arrives with the next release.*

A scrubber has an air conditioner built in. While its controller's [thermostat](Area-Air-Controller#thermostat) is cooling and the scrubber is in any mode but Off, it cools the block in front of it, up to an [air conditioner's](Air-Conditioner) power (5,000 W), for an air conditioner's power draw on top of its own. The heat leaves the world. It has no thermostat of its own.

## The window

| Control or readout | |
|---|---|
| Mode | Off, Scrubbing, Siphoning, Panic |
| State | Taking gas, Settling, Nothing to take, Network full |
| Network | The pipes' pressure |
| ▼ W | The heat it takes, while cooling |
| Gases | Toggles for CO₂, CO, N₂O, O₂, N₂, H₂, CH₄ and water vapour, and the tags Toxic gases, Flammable gases and Oxidizers. Default: CO₂ and Toxic gases |

Under a controller every control is greyed.

## Numbers

| | |
|---|---|
| Volume in its network | 200 L |
| Stalls | At 50 atm (5,066 kPa) in its network: about 415 mol for a scrubber on its own |
| Power | As in the table, whenever it's in that mode, even with nothing to take. Cooling adds up to 60 FE/t |

## Redstone

*Not in 1.2.0.* Its window's **Redstone** row: ignored, high or low. Redstone only stops it, and it draws nothing while held. Under an area air controller's orders it runs only if both let it. See [Automation](Automation#redstone-setting).
