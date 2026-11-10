# Presets

The atmosphere preset is **Normal** or **Hardcore**. It sets the defaults of a few options. Everything else is the same under both.

| Option | Normal | Hardcore | What it does |
|---|---|---|---|
| `ambient_variant` | `NORMAL` | `HARDCORE` | Which version of each dimension's open air applies. Hardcore's Nether is hot and CO₂-rich, and its End thin and cold. See [Zones and pressure](Zones-and-Pressure#the-open-air) |
| `combustion_forms_zones` | `false` | `true` | Whether a fire starting, or a furnace, smoker, blast furnace or campfire being lit, forms a zone in an enclosed room that has none |
| `planting_forms_zones` | `false` | `true` | Whether placing a crop, sapling or leaves forms a zone in an enclosed room that has none |
| `block_pressure_damage` | `false` | `true` | Whether a pressure difference breaks glass and other [fragile blocks](Airflow#breaking-glass) |
| `crop_photosynthesis_rate` | `0.125` | `0.0625` | The O₂ a crop or sapling in a zone makes from CO₂ at light 15, in mol/h. It scales with light, down to 0 in the dark |
| `leaf_photosynthesis_rate` | `0.0625` | `0.03125` | The same for a leaf block |
| `container_explosions_break_blocks` | `false` | `true` | Whether [tank](Gas-Tanks) and [canister](Canister) explosions break blocks. They hurt entities either way |

With Ad Astra installed, the preset also picks the [adapter's mode](Ad-Astra#oxygen-distributors): Cooperative under Normal, Authoritative under Hardcore.

**What forms zones under both presets:** gas added to an enclosed room by a device, a leak or a command, and a breach of an existing zone. Hardcore adds combustion and planting on top. A trigger counts when it happens: a fire appearing, a block being lit, a plant being placed. Growing, going out and switching the preset don't count, so fires and plants already in place need relighting or replanting.

## Choosing the preset

Set `preset` in [`zas-server.toml`](Server-Configuration), or use [`/zas preset`](Commands#preset):

```
/zas preset hardcore
```

## Overriding one option

Each option sits under `[preset_options]`, either as `"preset"`, which follows the preset, or as a value, which overrides it under either preset and stays when the preset changes.

```toml
# Normal, but with Hardcore's Nether and End.
preset = "NORMAL"

[preset_options]
	ambient_variant = "HARDCORE"
	combustion_forms_zones = "preset"
```

Or in game:

```
/zas preset override ambient_variant HARDCORE
/zas preset clear ambient_variant
```

A value that isn't valid for its option goes back to `"preset"` when the file loads, with a warning.

## Which file a change goes to

`/zas preset` writes to the file it read and names it:

- **A world with its own `serverconfig/zas-server.toml`:** that file.
- **A singleplayer world without one:** the first change writes a copy into the world, holding the whole config. The shared `config/zas-server.toml` isn't touched, so other worlds keep their values.
- **A dedicated server:** the world's copy if it has one, else `config/zas-server.toml`.

A copy written by hand can be one line, `preset = "HARDCORE"`. NeoForge fills in the rest when the world loads.

While a session that made a copy is running, editing the shared `config/zas-server.toml` reloads from it, and ZAS³ then puts the world's own values back. Edit the world's copy instead.
