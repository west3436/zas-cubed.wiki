# Labels

*Not in 1.0.0. Arrives with the next release.*

A name you give a device, so you can tell several of one kind apart: "Supply north" instead of the third vent in a list.

## What takes a label

Every block a controller links or lists, and the controllers themselves:

[vent](Vent), [scrubber](Scrubber), [pressure pump](Pressure-Pump), [volume pump](Volume-Pump), [filter](Filter), [mixer](Mixer), [water electrolyzer](Water-Electrolyzer), [igniter](Igniter), [fire alarm](Fire-Alarm), [recharger](Recharger), [air sensor](Air-Sensor), [airlock](Airlock), [large airlock](Large-Airlock), [firelock](Firelock) and a door with one fitted, [airlock controller](Airlock-Controller), [area air controller](Area-Air-Controller) and [central atmospherics controller](Central-Atmospherics-Controller).

Heaters and air conditioners take none.

## Setting one

| | |
|---|---|
| **Renamed item** | Rename the device's item in an anvil and place it. A renamed firelock fitted to a door or an airlock labels it, unless it has a label already |
| **Name tag** | Rename a name tag in an anvil and use it on the device, on any of its blocks. The tag is used up, as on a mob. The device doesn't open or move |
| **Its window** | Click the pencil ✎ in the title bar and type. **Enter**, the pencil or a click anywhere else keeps it. **Esc** drops it |

The pencil is in the window of a vent, scrubber, pump, filter, mixer, electrolyzer, airlock controller, area air controller and central controller. The other devices have no window: use an item or a name tag.

## Changing and clearing

- Set it again, any of the three ways.
- **Clear it** with a name tag that has no name, which is kept, or by keeping an empty line in the window.

## Where it shows

| | |
|---|---|
| [Area air controller](Area-Air-Controller), Parts tab | The label in place of the part's kind. Hover for both |
| [Area air controller](Area-Air-Controller), Central line | The central controller's label in place of its position. Hover for the position |
| [Central controller](Central-Atmospherics-Controller) | The label in place of the controller's position. Hover for both |
| [Airlock controller](Airlock-Controller), slots | The label in place of the part's position |
| A device's window, while a controller runs it | The notice names the controller by its label |
| [Multitool](Multitool) | Its messages name a labelled part and controller: "Linked Supply north to the area air controller Bridge" |
| The device's own window | The label first in the title bar, then the kind |
| [Jade](Jade) | The label as the block's name |
| [CC: Tweaked](CC-Tweaked) | `label` in each entry of `getParts()` and `getControllers()` |

A label too long for its place ends in "…".

## Rules

- At most 32 characters of plain text. Colours, formatting codes and line breaks are dropped.
- Anyone who can use the device can label it. A spectator can't.
- It is saved with the block and survives a restart and a turn of the [wrench](Wrench).
- It is lost when the block is broken or wrenched off: the item that drops is plain, as it is for the device's settings. Picking the block in creative with Ctrl gives an item with the label as its name.
