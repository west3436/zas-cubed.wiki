# Modern Industrialization

*Not in 1.2.0: comes with the next release.*

With [Modern Industrialization](https://modrinth.com/mod/modern-industrialization) installed, its gases are ZAS³ gases, in its tanks and in ZAS³'s pipes. A Modern Industrialization tank of oxygen joins a ZAS³ pipe, and a pipe of oxygen fills its fluid pipes.

Nothing is needed but the mods: the adapter is inside the ZAS³ jar and turns itself on. The tanks join through ZAS³ Atmospherics' pipes, as any mod's [fluid gases](Datapack-Fluid-Gases) do, so with the content off only the gases are there.

| | |
|---|---|
| Supported | Modern Industrialization 2.2.27 and newer, for Minecraft 1.21.1 |
| Older Modern Industrialization | The adapter stays off, with one warning in the log. Both mods still run. Its fluids carry no `c:` tags before 2.2.27 |
| No Modern Industrialization | Nothing of the adapter loads |

## Gases

| Its fluid | Gas | Arrives at | Back into a tank as it |
|---|---|---|---|
| Oxygen, nitrogen, hydrogen, methane | The ZAS³ gas of its name | 20 °C | Yes |
| Argon, helium, helium-3 | The gas of its name, as with [NuclearCraft](NuclearCraft#gases) | 20 °C | Yes |
| Chlorine, deuterium, tritium | The gas of its name, as with [Mekanism](Mekanism#gases-the-adapter-adds) | 20 °C | Yes |
| Ethylene | Ethene | 20 °C | Yes |
| Steam | Water vapour | 100 °C | At 100 °C and hotter |
| High-pressure steam | Water vapour | 110 °C | At 110 °C and hotter |

- Chlorine is toxic, and a [gas mask](Masks) filters it.
- Argon, helium, helium-3, chlorine, deuterium, tritium and ethene exist only while a mod that has them is installed. With NuclearCraft or Mekanism too, each is defined once.
- Modern Industrialization gives its fluids no temperature, so its steam arrives at boiling. High-pressure steam arrives ten degrees hotter, so steam put into a pipe comes back out as steam, and as high-pressure steam only once the vapour is heated to 110 °C.
- Amounts are as for any mod's [fluid gases](Datapack-Fluid-Gases#amounts): 1 mB is 1 L at one atmosphere.

Not mapped: acetylene, vinyl chloride, helium plasma, and heavy water steam and its high-pressure form. ZAS³ has none of those gases.

If Modern Industrialization is removed, worlds holding these gases still load; a gas no mod defines is dropped as for any [removed gas](Datapack-Gases).
