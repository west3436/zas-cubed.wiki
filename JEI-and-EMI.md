# JEI and EMI

With [JEI](https://modrinth.com/mod/jei) or [EMI](https://modrinth.com/mod/emi) on the client, ZAS³ adds its gases and gas reactions to the recipe viewer. Neither is needed. Without them nothing changes.

| Viewer | Versions |
|---|---|
| JEI | 19.21.0.247 and newer 19.x |
| EMI | 1.1.13 and newer 1.x |

With any other version the pages turn themselves off, with one warning in the log, and the game starts as usual.

With both installed, EMI shows the pages once.

## Gases

Every gas the server defines is in the viewer's list, as a cloud in the gas's colour. Search `@zas` to find them.

A gas's page shows:

| | |
|---|---|
| Name and formula | |
| Weight icon | Molar mass, in g/mol |
| Vessel icon | Heat capacity at constant volume, in J/(mol·K) |
| Flame, ring or skull | The gas is in `#zas:flammable`, `#zas:oxidizer` or `#zas:toxic` |
| Label icon | Any other [gas tag](Datapack-Gases#gas-tags) the gas is in |

## Gas reactions

Every [reaction](Datapack-Fire-and-Reactions#reactions) the server loads has a page under **Gas Reactions**. What it takes is left of the arrow, what it makes is right. A number on a gas is its amount in mol, such as 0.5 or 2. Catalysts sit under the arrow.

Below are its conditions. Point at one for its name.

| Icon | Example | Meaning |
|---|---|---|
| Spark | | Needs an ignition source |
| Flame | 537 °C | Lights by itself at this temperature |
| Thermometer | ≥577 °C | The temperature it runs at |
| Pie | CH₄ 5–15% | The share of the air a gas must be. For a fuel, its flammable range |
| Pie, gauge | O₂ ≥14%, O₂ ≥10 kPa | The [oxygen fire needs](Fire#oxygen-for-fire). From the temperature it lights by itself at, only the pressure counts |
| Clock | 1.2%/s @ 727 °C | How much of the gas reacts in a second, at that temperature |
| Peak | 250 kJ/mol | Activation energy: how much faster it gets with heat |
| Red waves | 802 kJ/mol | Heat released |
| Blue waves | | Heat absorbed |
| Gear | | A reaction a mod runs in code. Only its type and conditions show |

Methane has two pages. The second, marked O₂ <18%, is how it burns in thin oxygen: see [Fire](Fire).

**Uses and recipes.** Ask the viewer for a gas's uses to see every reaction that takes it, and for its recipes to see every reaction that makes it.

Temperatures and pressures are in [your units](Client-Configuration).

**With [Applied Energistics 2](Applied-Energistics-2)** *(not in 1.1.0)*, drag a gas from EMI onto a bus's or level emitter's filter to set it to that gas. Only EMI does this: AE2 for 1.21.1 takes nothing dragged from JEI.

The pages show what the server sends, so a datapack's gases and reactions are there too. The oxygen fire needs comes from the server's settings.

## What the pages don't show

Devices and blocks that make or use gas aren't in the viewer:

- The [water electrolyzer](Water-Electrolyzer)
- Furnaces, campfires and fire: see [Fire](Fire)
- Plants: see [Gases](Gases#plants)
- [Scrubbers](Scrubber)

## For pack makers

- **Colour.** A gas shows in its `visibility.color`. Without one, the eight built-in gases and those the [Mekanism](Mekanism#gases-the-adapter-adds) and [NuclearCraft](NuclearCraft#gases) adapters add keep the colours the device windows use, and any other gas is grey. `visibility` also makes the gas show in the world.
- **Gas names** come from the gas's `name` translation key.
- **Tag names** come from the translation key `gas_tag.<namespace>.<path>`. A tag without one shows as `#namespace:path`.
- **Reactions** resend to players after `/reload`.
