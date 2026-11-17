# Datapack: ambients

A dimension's *ambient* is its open air: the gas outside every zone. Each file defines one dimension's, keyed by the dimension id:

```
data/<namespace>/zas/ambient/<path>.json   →   dimension <namespace>:<path>
```

So `data/minecraft/zas/ambient/the_nether.json` defines the Nether. A datapack replaces a shipped ambient by providing the same file.

```json
{
  "partial_pressures": {
    "zas:nitrogen": 80.04675,
    "zas:oxygen": 21.27825
  },
  "temperature": 293.15,
  "presets": {
    "hardcore": {
      "moles": { "zas:nitrogen": 13.0, "zas:oxygen": 3.5 },
      "temperature": 263.15
    }
  },
  "excluded": false
}
```

An **atmosphere** has exactly one of `partial_pressures`, `moles` or `vacuum`, and a `temperature`:

| Field | Type | Meaning |
|---|---|---|
| `partial_pressures` | object | Gas id → partial pressure in kPa, ≥ 0 |
| `moles` | object | Gas id → moles per 1,000 L (one full block), ≥ 0, at the given temperature |
| `vacuum` | `true` | No gas at all |
| `temperature` | number | K, ≥ 0, and above 0 when there is gas. Required, except for a vacuum, which defaults to 2.7 K |

A **file** has these fields, all optional, but it must give an atmosphere for at least one preset, exclude the dimension or seal its limits:

| Field | Type | Meaning |
|---|---|---|
| the atmosphere fields | | The ambient under every preset, unless `presets` overrides it |
| `presets` | object | `"normal"` and/or `"hardcore"` → an atmosphere for that [preset](Presets) only |
| `excluded` | boolean | `true` turns simulation off in the dimension: no zones form, but its ambient still applies to hazards. Default `false` |
| `sealed_world_limits` | boolean | `true` makes the build height and world border gas-tight, as for a station with a ceiling. Otherwise a face past them is open to the ambient. Default `false` |

**Which ambient applies:** the variant for the active preset (or the one `ambient_variant` overrides it with), else the file's top-level atmosphere. A datapack file beats anything a mod supplies from code, so a pack always has the final say. With nothing for the active preset, a mod's or a [KubeJS](KubeJS#a-dimensions-open-air) script's provider applies, then what another mod's data says of the dimension, such as [Ad Astra](Ad-Astra#planets)'s planet files or [Sable's](Create-Aeronautics#air-from-sables-data) `base_pressure`, or else standard air: 101.325 kPa, 293.15 K, 79 % N₂, 21 % O₂.

A file naming a gas the server doesn't define is skipped with an error, and the dimension falls back as above. Unknown fields are ignored with a warning. Ambients reload with `/reload`. Server operators can also exclude dimensions with `excluded_dimensions` in the [server config](Server-Configuration).

## Shipped ambients

| Dimension | Normal | Hardcore |
|---|---|---|
| `minecraft:overworld` | Standard air, 293.15 K | Standard air, 293.15 K |
| `minecraft:the_nether` | Standard air, 313.15 K | CO₂ 12 kPa, O₂ 18 kPa, N₂ 71.325 kPa, 340 K |
| `minecraft:the_end` | Standard air, 293.15 K | O₂ 8.4 kPa, N₂ 31.6 kPa, 263.15 K |

Standard air is N₂ 80.04675 kPa and O₂ 21.27825 kPa.
