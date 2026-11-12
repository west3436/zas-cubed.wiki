# Getting started

ZAS³ gives Minecraft real air. Sealed rooms hold gas with a pressure, a temperature and a mix of gases. Air rushes through breaches, fires burn the oxygen, and you need a suit and a tank to survive vacuum. It's inspired by the atmospherics of Space Station 13.

## Installing

Download the jars from [GitHub Releases](https://github.com/west3436/zas-cubed/releases). The [Changelog](Changelog) says what's new.

It runs on Minecraft 1.21.1 with NeoForge. It comes as two jars:

| Jar | |
|---|---|
| **ZAS³** (`zas-<version>.jar`) | Two mods in one file. **ZAS³** (`zas`) is the air itself: zones, gases, fire, heat, airflow, breathing and hazards. **ZAS³ Atmospherics** (`zas_atmos`) adds the blocks and items: pipes, pumps, vents, controllers, doors, suits, tanks and tools |
| **ZAS³ Ponder** (`zas_ponder-<version>.jar`) | Optional, client only: animated guides to the devices, through Ponder |

Install ZAS³ on the server and every client. ZAS³ Ponder only goes on clients.

*Not in 1.0.0. Arrives with the next release.*

The animated guides are part of ZAS³ and show whenever Ponder is installed. Ponder comes with [Create](https://modrinth.com/mod/create) 6.0.10 or newer, and with ZAS³ Ponder, which now holds only Ponder and Flywheel: with Create you don't need it. Hold the Ponder key (**W**) over a device or tool in an inventory, or look under **ZAS³ Atmospherics** in Ponder's index.

For the air without the blocks and items, turn ZAS³ Atmospherics off in `zas_atmos-startup.toml`: see [Server configuration](Server-Configuration#zas_atmos-startuptoml).

## What changes in your world

At first, nothing you'd notice.

- **Open air never changes.** Outside, in caves and in rooms you haven't sealed, the air is the dimension's normal air. It never runs out.
- **A sealed room gets its own air** only when something changes it: a device adds or removes gas, a leak, or an [area air controller](Area-Air-Controller) on its wall. See [Zones and pressure](Zones-and-Pressure).
- **Fire needs oxygen.** A furnace in a sealed room with its own air uses the oxygen up and stops. See [Fire](Fire).
- **No dimension is airless by default.** Vacuum comes from datapacks and other mods, such as [Ad Astra](Ad-Astra)'s planets. Under the Hardcore preset, the Nether's air is full of CO₂ and the End's is too thin: see [Presets](Presets).

## Keys

| Key | |
|---|---|
| **I** | Switch [internals](Suits-and-Internals#internals) on or off: breathe from your tank |
| **B** | Switch [magnetic boots](Magnetic-Boots) on or off |

Change them in Minecraft's controls.

## Seeing the air

Gas is invisible. To see it:

- Craft an [atmos analyzer](Atmos-Analyzer). Use it on the air, a pipe or a canister.
- Watch the [HUD](HUD-and-Sounds). Icons appear at the right of the screen when the air is getting dangerous.
- With [JEI or EMI](JEI-and-EMI), look a gas up to see what it is and what it reacts with.

## Where to go next

1. [Your first room](Your-First-Room): seal a room, and give it a controller, power and air.
2. [Suits and internals](Suits-and-Internals): go out into vacuum and come back.
3. [Devices and tools](Devices-and-Tools): everything you can build.
