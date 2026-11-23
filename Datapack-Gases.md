# Datapack: gases

Each file defines one gas:

```
data/<namespace>/zas/gas/<path>.json   →   gas id <namespace>:<path>
```

```json
{
  "name": "gas.example.argon",
  "formula": "Ar",
  "molar_mass": 0.039948,
  "molar_heat_capacity": 12.47,
  "visibility": {
    "color": "#B080FF",
    "density_threshold": 0.01
  },
  "phase": {
    "melting_point": 83.8,
    "boiling_point": 87.3,
    "latent_heat_fusion": 1180,
    "latent_heat_vaporization": 6430
  },
  "sources": {
    "molar_mass": "CIAAW standard atomic weight of Ar",
    "molar_heat_capacity": "C_v = 3/2 R for a monatomic ideal gas"
  }
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | Translation key of the display name. Without a translation, the key itself shows |
| `formula` | string | yes | The label shown in the HUD and analyzer, such as `O₂` |
| `molar_mass` | number | yes | kg/mol, above 0 |
| `molar_heat_capacity` | number | yes | C_v, the heat capacity at constant volume, in J/(mol·K), above 0. Give C_v, not C_p |
| `visibility` | object | no | Leave out for an invisible gas |
| `visibility.color` | string | in `visibility` | `"#RRGGBB"`. Also the colour of the gas's icon in [JEI and EMI](JEI-and-EMI), where a gas of your own without one is grey |
| `visibility.density_threshold` | number | in `visibility` | Molar density in mol/L above which the gas shows, above 0 |
| `phase` | object | no | When the substance melts, boils or sublimes, at 101.325 kPa. Stored but not used yet |
| `phase.melting_point`, `phase.boiling_point` | number | no | K. The boiling point is above the melting point |
| `phase.latent_heat_fusion`, `phase.latent_heat_vaporization` | number | no | J/mol |
| `phase.sublimation_point`, `phase.latent_heat_sublimation` | number | no | For a substance with no liquid at 101.325 kPa, such as CO₂. Excludes the melting and boiling points |
| `sources` | object | no | Citations by field name. Not read by the game |

All phase values are above 0, and a `phase` object needs at least one.

- **Gases load when the server starts.** A `/reload` that changes them applies at the next start.
- **Removing a gas:** worlds holding it still load. When a chunk loads, its moles of that gas are dropped, with a warning naming the gas, the amount, the chunk and the zones. The zone keeps its other gases.

  ```
  [minecraft:overworld] Dropped 40 mol of mypack:argon saved in chunk [3, -2], which the gas registry no longer defines: 40 mol in zone 17 at 52 64 -30
  ```

## Built-in gases

None of them is visible.

| Gas | Formula | Molar mass (kg/mol) | C_v (J/(mol·K)) | Tags |
|---|---|---|---|---|
| `zas:oxygen` | O₂ | 0.031998 | 21.06 | oxidizer |
| `zas:nitrogen` | N₂ | 0.028014 | 20.81 | |
| `zas:carbon_dioxide` | CO₂ | 0.044009 | 28.81 | |
| `zas:nitrous_oxide` | N₂O | 0.044013 | 30.30 | oxidizer, toxic |
| `zas:water_vapor` | H₂O | 0.018015 | 25.28 | |
| `zas:hydrogen` | H₂ | 0.002016 | 20.52 | flammable |
| `zas:carbon_monoxide` | CO | 0.028010 | 20.83 | flammable, toxic |
| `zas:methane` | CH₄ | 0.016043 | 27.32 | flammable |

Molar masses are sums of the CIAAW 2024 abridged standard atomic weights. Heat capacities are C_p at 298.15 K from the NIST-JANAF tables, less R. Each file cites its sources.

With Mekanism installed, six more gases are defined: see [Mekanism](Mekanism#gases-the-adapter-adds). With NuclearCraft, eighteen: see [NuclearCraft](NuclearCraft#gases). With Modern Industrialization, seven: see [Modern Industrialization](Modern-Industrialization#gases). A gas two of them share is defined once. A gas a datapack adds has no Mekanism chemical until the pack [maps it onto one](Mekanism#datapack-the-chemical-map).

## Gas tags

Gas tags group gases for fire, hazard and device logic, so gases that datapacks and addons add are handled once they're tagged. They use Minecraft's tag format:

```
data/<namespace>/tags/zas/gas/<path>.json   →   gas tag #<namespace>:<path>
```

```json
{
  "values": [
    "mypack:chlorine",
    "#zas:flammable",
    { "id": "othermod:phosgene", "required": false }
  ]
}
```

They behave as Minecraft's tags do: files in several packs add up, `"replace": true` drops what lower packs added, `#tag` includes another tag, `"required": false` allows a missing gas, and NeoForge's `"remove"` list takes gases out. A tag naming a missing required gas fails as a whole. Gas tags load with the gases, when the server starts.

| Tag | Gases | Read by |
|---|---|---|
| `#zas:oxidizer` | oxygen, nitrous oxide | Fire logic, and warnings about fuel mixed with an oxidizer |
| `#zas:flammable` | hydrogen, methane, carbon monoxide | Fire logic, and devices that warn of flammable mixtures |
| `#zas:toxic` | carbon monoxide, nitrous oxide | Gas masks, which filter them out of the breath, and the scrubber, which removes them and CO₂ by default |

CO₂ isn't in `#zas:toxic`: it harms only at high partial pressure, which its [hazard profile](Datapack-Life-Support) covers.

With [Mekanism](Mekanism#gases-the-adapter-adds) installed, `#zas:toxic` also holds chlorine, hydrogen chloride and sulfur dioxide. With [NuclearCraft](NuclearCraft#toxic-gases), chlorine, sulfur dioxide, nitric oxide, nitrogen dioxide, fluorine, ammonia, oxygen difluoride, diborane and sulfur trioxide. With [Modern Industrialization](Modern-Industrialization#gases), chlorine.

**Naming a tag.** Device windows and [JEI and EMI](JEI-and-EMI) show a gas tag by the translation key `gas_tag.<namespace>.<path>`, such as `gas_tag.mypack.noble` for `#mypack:noble`. Without one, the tag shows as `#mypack:noble`.
