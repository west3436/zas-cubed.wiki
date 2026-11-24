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

## One switch for every mod

The preset belongs to [SS13 Framework](https://github.com/west3436/ss13-framework), which ZAS³ carries inside its jar. Every mod built on the framework registers its options with the same switch, so choosing Hardcore once sets ZAS³'s options and those of the other mods. In the framework's file and its commands, ZAS³'s options are named `zas:<option>`, such as `zas:ambient_variant`.

## Choosing the preset

Use [`/zas preset`](Commands#preset), or the framework's own `/ss13 preset`, which is the same command:

```
/zas preset hardcore
```

Or set `preset` in `ss13_framework-presets.toml` (see [below](#the-preset-file)).

## Overriding one option

Each option either follows the preset or holds an override, a value that applies under either preset and stays when the preset changes.

```
/zas preset override ambient_variant HARDCORE
/zas preset clear ambient_variant
```

Under `/zas`, an option's name on its own is ZAS³'s. Under `/ss13 preset`, give the full name, `zas:ambient_variant`, wherever another mod has an option with the same name.

## The preset file

The preset and the overrides are kept in `ss13_framework-presets.toml`, with the `serverconfig/` and `config/` folders the same as NeoForge's [server configs](Server-Configuration):

```toml
# Normal, but with Hardcore's Nether and End.
preset = "NORMAL"

[options.zas]
	ambient_variant = "HARDCORE"
	combustion_forms_zones = "preset"
```

`"preset"` follows the preset. A value the option doesn't accept is ignored with a warning in the log, and the option follows the preset. The file lists every option with a comment giving its valid values and both defaults. An edit applies within a second, with no reload.

Which file a change goes to:

- **A world with its own `serverconfig/ss13_framework-presets.toml`:** that file.
- **A singleplayer world without one:** the first change writes the world's own copy. The shared `config/ss13_framework-presets.toml` isn't touched, so other worlds keep their values.
- **A dedicated server:** the file it read, the world's copy if it has one, else `config/ss13_framework-presets.toml`.

`/zas preset` names the file each change was saved to.

## Worlds from 1.2.0

ZAS³ 1.2.0 kept the preset in `zas-server.toml`, under `preset` and `[preset_options]`. Those keys are still in the file, marked as moved. When a world starts, a preset or override still there is carried over to `ss13_framework-presets.toml` once:

- **From the world's own `serverconfig/zas-server.toml`, or on a dedicated server:** carried over. The old keys are then set back to `NORMAL` and `"preset"`, so it happens only once.
- **From the shared `config/zas-server.toml` in singleplayer:** carried over into each world that has no `serverconfig/ss13_framework-presets.toml` yet, which gives it one. The shared file is left alone, since other worlds read it too. To stop new worlds taking it, set its `preset` back to `NORMAL` and its options back to `"preset"`.

A world with its own config copy keeps its preset and its overrides.

The preset is kept on the server. A client connected to a dedicated server doesn't receive it. The only client-side reader is the debug overlay's open-air line, which shows the Normal air there.
