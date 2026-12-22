# Airlock controller

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/airlock_controller.png" width="96" height="96" align="right" alt="Airlock Controller">

Runs a two-door airlock. To let you through, it bolts both doors, pumps the chamber to match the far side, then opens the far door.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/electronics.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#electronics">Electronics</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/console_screen.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#console-screen">Console Screen</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/subspace_ansible.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#subspace-ansible">Subspace Ansible</a></sub></td><td rowspan="2" align="center" width="40">→</td><td rowspan="2" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/airlock_controller.png" width="48" height="48" alt=""><br><b>Airlock Controller</b></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

*Shapeless: any arrangement.*

## What you need

- A chamber between two [airlocks](Airlock) (or [large airlocks](Large-Airlock)): the **inner door** to your base, the **outer door** to the outside.
- Three [air sensors](Air-Sensor): one in the chamber, one inside past the inner door, one outside past the outer door.
- One or more [vents](Vent) in the chamber, piped to a gas supply and somewhere to dump gas.
- The airlock controller, on a wall.

## Setting it up

1. **Place the controller** on a wall.
2. **Power it** from an [area air controller](Area-Air-Controller): put it in that controller's room, or link it. To link it, select the area air controller with the [multitool](Multitool) and sneak-use the airlock controller.
3. **Link its parts** (below).

## Linking its parts

1. **Use** the [multitool](Multitool) on the airlock controller to select it.
2. **Use** it on each door, sensor and vent. Use a linked part again to unlink it.

The controller guesses where each part goes:

- **Doors:** a door with open air beyond it is the outer door. Otherwise the door with the lower pressure beyond it is.
- **Sensors:** by where they are: in the chamber, or past a door.

To choose a slot yourself, click its button in the controller's window: it lights up. The next door or sensor you link goes there. A part of the wrong kind is refused with a buzz. So is a door that another airlock controller has: unlink it there first. You needn't put the multitool away: using it on the controller already selected opens the window.

The slots are Inner door, Outer door, Inner sensor, Outer sensor and Chamber sensor. Vents have no limit.

## Going through

Ask for a cycle in any of these ways:

- Use a bolted door: it cycles toward that door.
- Press an [air sensor](Air-Sensor).
- Click Cycle under Inner or Outer in the window.

Then:

1. Both doors close and bolt.
2. The vents siphon the chamber if it's above the far side's pressure, or blow if it's below.
3. Within 5 kPa, the far door unbolts and opens. The other stays bolted.

**Which way a sensor sends you:** away from the side last used. The side in use is the one whose door alone is unbolted, or else the door opened last. With no history, pressing a sensor cycles away from that sensor's side; the chamber sensor cycles toward the inner door.

A cycle needs both doors, the chamber sensor and the far side's sensor. It's refused while one is running, or without power.

**Stop** in the window ends a cycle and leaves both doors bolted.

## The window

| | |
|---|---|
| State | Idle, Cycling, Siphoning, Blowing. Stop shows while cycling |
| Pressures | Inner, Chamber, Outer. "No sensor" in red if a sensor is missing |
| Doors | Green open, grey closed, red bolted, dim not set |
| Cycle | Under Inner and under Outer |
| Slots | One row each: the slot button, a status dot, the part's position, and ✕ to clear it |

A [labelled](Labels) part shows its label in its slot in place of its position.

Clearing a door's slot unbolts that door and stops any cycle. Breaking the controller unbolts both doors. One that isn't loaded unbolts when it next loads.

## Power

| | |
|---|---|
| Power | 1 FE/t, plus each linked vent's use |

Its vents take orders only from it, never from an area air controller. When it's idle, they're off.
