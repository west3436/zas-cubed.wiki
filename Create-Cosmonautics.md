# Create Cosmonautics

With [Create Cosmonautics](https://modrinth.com/mod/create-cosmonautics) installed, a sealed, pressurised ZAS³ room is breathable in deep space and on its Moon, where Cosmonautics' own check finds no air.

| | |
|---|---|
| Supported | Create Cosmonautics 26.08.291 and newer, for Minecraft 1.21.1 |
| Older Cosmonautics | The adapter stays off, with one warning in the log. Both mods still run |
| Extra download | None. The adapter is in the ZAS³ jar |
| Without Cosmonautics | Nothing here loads |

Cosmonautics needs [Create Aeronautics](Create-Aeronautics) and [Sable](Sable), whose adapters come along too.

## What changes

Cosmonautics stops you breathing in deep space, on its Moon, and high above the Overworld. With ZAS³ its check gives way where ZAS³ finds you breathing:

| Where | Breathable |
|---|---|
| A sealed [zone](Zones-and-Pressure) with enough O₂ | Yes, as ZAS³ decides. Too little O₂, or none, and you can't |
| On [internals](Suits-and-Internals#internals) with a tank | Yes, anywhere |
| In the open | No, as Cosmonautics has it |
| Under water | Vanilla's rule, as always |

- **The Moon is a vacuum.** Its open air comes from Sable's data for it, a `base_pressure` of 0: see [Air from Sable's data](Create-Aeronautics#air-from-sables-data).
- **The air bubbles agree.** The server tells your game when a room lets you breathe.
- **ZAS³'s [hazards](Breathing-and-Hazards)** apply as everywhere else.
