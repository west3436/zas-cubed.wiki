# Fluid gases

Many mods keep their gases as fluids: oxygen, hydrogen or steam in a fluid tank, moved by fluid pipes. ZAS³ matches those fluids to its gases by **fluid tag**, so a tank of another mod's oxygen joins a ZAS³ pipe, and a pipe of oxygen fills that mod's fluid pipes, with no adapter for that mod.

This page is for pack makers: which tags are mapped, how to map more, and how fluid amounts become gas.

## What joins

| Side by side | What happens |
|---|---|
| A pipe part and a block with a fluid tank that holds a mapped fluid, or would take one | The pipe grows an arm to it. Each atmos tick the pipe and the tank share gas until they are level |
| Another mod's fluid pipe or machine, and a pipe part | It sees the pipe as a fluid tank of the gas the pipe holds, and can fill it or drain it |
| A pipe part and a water tank, or any tank of a fluid that isn't mapped | Nothing. The pipe's end stays open |

A pipe joins wherever it would join a [Mekanism](Mekanism#parts-a-tube-connects-to) tube, through the same faces.

- **A full tank is at one atmosphere.** A tank of 16,000 mB is 16,000 L at [1 mB to 1 L](#amounts): full, it holds what 16 blocks of the gas at 101.3 kPa hold. A pipe above that pressure fills it, and a pipe below it draws from it.
- **Out of a pipe: only a nearly pure gas,** as into Mekanism. A fluid tank holds one fluid and a pipe holds a mixture, so gas leaves only while one gas is at least 99 % of what the pipe holds, and only as much as keeps what stays at 99 %. The share is `[fluids] min_purity` in [`zas_atmos-server.toml`](Server-Configuration#other-sections).
- **Into a pipe:** any mapped fluid, whatever the pipe holds, up to the pipe's limit.
- **A tank that holds another fluid,** such as water, is left alone. A pipe's arm to a tank goes once the tank holds a fluid that isn't mapped.
- **Mekanism's blocks** join through Mekanism's chemicals, never through their fluid tanks too, so nothing is counted twice. Mekanism's liquid oxygen, liquid hydrogen and the other liquefied gases are liquids, not gases: they never enter a pipe. See [Mekanism](Mekanism).

## Amounts

**1 mB is 1 L of gas at 101.325 kPa and 20 °C**, about 0.0416 mol, for every fluid that is a gas. 1,000 mB fill one block at one atmosphere.

It's one setting for every mod: `[units] litres_per_millibucket` in [`zas-server.toml`](Server-Configuration#units), 0.001 to 1,000. A Mekanism chemical and another mod's fluid of the same gas count the same.

Gas turns into whole mB only, rounded down. The rest stays where it was, so nothing is made or lost.

## Which fluids are gases

ZAS³ maps these `c:` tags, the ones mods share:

| Fluid tag | Gas | Arrives at |
|---|---|---|
| `#c:oxygen` | `zas:oxygen` | 20 °C |
| `#c:hydrogen` | `zas:hydrogen` | 20 °C |
| `#c:nitrogen` | `zas:nitrogen` | 20 °C |
| `#c:carbon_dioxide` | `zas:carbon_dioxide` | 20 °C |
| `#c:carbon_monoxide` | `zas:carbon_monoxide` | 20 °C |
| `#c:methane` | `zas:methane` | 20 °C |
| `#c:nitrous_oxide` | `zas:nitrous_oxide` | 20 °C |
| `#c:steam` | `zas:water_vapor` | The fluid's own temperature, at least 100 °C |
| `#c:high_pressure_steam` | `zas:water_vapor` | The fluid's own temperature, at least 110 °C |

With [Mekanism](Mekanism) or [NuclearCraft](NuclearCraft) installed, `#c:chlorine`, `#c:sulfur_dioxide`, `#c:ethene`, `#c:deuterium` and `#c:tritium` are mapped too. With NuclearCraft, its other gases and steams: see [NuclearCraft](NuclearCraft#in-tanks-and-pipes). With [Modern Industrialization](Modern-Industrialization), `#c:argon`, `#c:helium`, `#c:helium_3` and `#c:ethylene`.

A fluid in none of these tags, or in [`#zas_atmos:never_gas`](#never-gas), is never gas.

## Datapack: the fluid map

Each file maps one fluid tag, and its path names the tag:

```
data/<namespace>/zas/fluid_gas/<path>.json   →   fluid tag #<namespace>:<path>
```

```json
{ "gas": "zas:oxygen" }
```

```json
{ "gas": "zas:water_vapor", "temperature": "fluid", "min_temperature": 373.15 }
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `gas` | string | yes | The gas every fluid in the tag is |
| `temperature` | number or `"fluid"` | no | K. The temperature the gas arrives at. `"fluid"`: the fluid's own, from its fluid type. Without it, 20 °C (293.15 K) |
| `min_temperature` | number | no | K. The gas arrives at least this hot, and leaves as this tag's fluids only once it is |
| `one_way` | boolean | no | `true`: the gas never turns back into this tag's fluids |

- **One file per tag.** Two packs that map the same tag ship the same file, and the one higher in the pack list wins, as for any data file. A fluid is never counted twice.
- **To map another mod's gas,** tag its fluids and map the tag. Use a `c:` tag where the gas has one, so every mod that tags its fluid joins in. A tag of your own works as well:

  `data/mypack/tags/fluid/argon.json` and `data/mypack/zas/fluid_gas/argon.json`, with a gas `mypack:argon` defined as on [Gases](Datapack-Gases).
- **A fluid in two mapped tags** is the gas of the tag whose id sorts first, and a warning names both.
- **A gas no server defines** leaves its file skipped, with a warning.
- **To remove a shipped mapping,** ship a file of the same name holding only a failed condition: `{"neoforge:conditions": [{"type": "neoforge:false"}]}`.

Changes load when the server starts and on `/reload`.

### Temperature

A fluid has a temperature on its fluid type, but most mods leave it at the default, 300 K, for gases and liquids alike. So by default a gas arrives at 20 °C, as from Mekanism. Map a tag with `"temperature": "fluid"` where its mods set real temperatures: steam is the case, and a mod that has steam at 100 °C, 110 °C and hotter puts each into the pipe at its own temperature.

Where several fluids are one gas, the gas leaves as the hottest one it is hot enough for, by `min_temperature`, or by the fluid's own temperature for `"fluid"`. Water vapour at 105 °C leaves as 100 °C steam, not 110 °C steam. Below 100 °C it leaves as no steam at all.

### Never gas

Some mods tag a liquefied gas with its gas's `c:` tag: Mekanism's liquid oxygen is in `#c:oxygen`. Put such fluids in the fluid tag `#zas_atmos:never_gas` and they stay fluids. The [Mekanism](Mekanism) data pack lists Mekanism's.

```json
{ "values": [ { "id": "mymod:liquid_oxygen", "required": false } ] }
```

in `data/zas_atmos/tags/fluid/never_gas.json`.

### No fluid view

A block that reaches ZAS³ gas as gas, and would also reach it as a fluid, would count it twice. Put such blocks in the block tag `#zas_atmos:no_fluid_view` and a gas block next to them shows them no fluid. AE2's cable bus is in it, for [Applied Energistics 2](Applied-Energistics-2)'s buses.

```json
{ "values": [ { "id": "mymod:gas_port", "required": false } ] }
```

in `data/zas_atmos/tags/block/no_fluid_view.json`.

## Invalid files

An invalid file is logged as an error naming the file and the field at fault, and skipped:

```
Skipping fluid gas mapping data/mypack/zas/fluid_gas/argon.json: temperature: must be a number in K or "fluid", got "hot"
```

See [Datapacks](Datapacks#invalid-files).
