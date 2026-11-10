# Datapack: fire and reactions

## Fuel profiles

How hard each fuel-burning block burns. The blocks that burn are those in [`#zas:combustion`](Datapack-Tags), and a profile gives their power:

```
data/<namespace>/zas/fuel_profile/<path>.json
```

```json
{
  "blocks": ["minecraft:furnace", "minecraft:smoker", "#minecraft:campfires"],
  "watts": 5000
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `blocks` | list | yes | Block ids, or block tags with a leading `#` |
| `watts` | number | yes | The power in W, 0 to 10,000,000 |
| `burning_on` | list | no | For fire: the blocks the fire burns on. The profile applies only then |

- **Burned as carbon.** A block burns its watts as C + O₂ → CO₂ at 394 kJ/mol, so 5 kW uses about 0.0127 mol of O₂ a second and makes as much CO₂. Its power also heats its zone. Below an O₂ fraction of 0.18, part of the carbon forms CO instead, with less heat.
- **Only in a zone.** Outside zones a burning block changes nothing. Below the fire oxygen threshold a fire goes out, a furnace pauses and a campfire goes out.
- **Which profile:** one whose `burning_on` matches beats one without; then one naming the block beats a tag's; then the file whose id sorts last wins. A fire burns on the block below it or, with air below, the first flammable block beside it.
- **A modded fuel block** needs a place in `#zas:combustion` with a boolean `lit` property, and a profile.

**Shipped:**

| File | Blocks | Power |
|---|---|---|
| `furnace.json` | furnace, smoker, campfires | 5 kW |
| `blast_furnace.json` | blast furnace | 10 kW |
| `fire.json` | `#minecraft:fire` | 10 kW |

The [generator](Generator) has none: it doesn't use the air.

## Block ignition

The gas temperature at which a flammable block beside a zone catches fire, in place of `[fire] block_ignition_temperature` (573 K) in the [server config](Server-Configuration):

```
data/<namespace>/zas/block_ignition/<path>.json
```

```json
{
  "blocks": ["#minecraft:wool", "#minecraft:leaves"],
  "temperature": 500
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `blocks` | list | yes | Block ids, or block tags with a leading `#` |
| `temperature` | number | yes | K, above 0, up to 100,000 |

Which blocks can burn stays vanilla's: a block catches only if vanilla calls it flammable. Naming stone does nothing. **Shipped:** `wool_and_leaves.json`, 500 K for wool, carpets and leaves.

## Ignition sources

What lights a flammable gas mixture, one source per file:

```
data/<namespace>/zas/ignition_source/<path>.json
```

```json
{
  "type": "block",
  "blocks": ["#minecraft:campfires"],
  "state": {"lit": "true"}
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `type` | string | yes, unless `enabled` is false | `block`, `spark`, `item_use`, `entity` or `explosion` |
| `enabled` | boolean | no | Default true |
| `blocks` | list | for `block` and `spark` | Block ids or `#` tags |
| `state` | object | no | Block state properties that must match, as in vanilla's predicates, such as `{"lit": "true"}` or `{"power": {"min": "1"}}`. Without it, a `block` source with a boolean `lit` property counts only while lit |
| `items` | list | for `item_use` | Item ids or `#` tags |
| `entities` | list | for `entity` | Entity type ids or `#` tags |

| Type | Lights |
|---|---|
| `block` | Continuously, while the block is there |
| `spark` | Once, when a block changes to one of these states: a lever thrown, a redstone wire's power changing |
| `item_use` | Once, on the side of the block the item is used on |
| `entity` | Once, where the entity appears. Not when it loads with its chunk |
| `explosion` | Once, at the explosion's centre |

A source only lights a mixture that can burn, in its own cell or a neighbouring cell of its zone.

**Shipped,** in `data/zas/zas/ignition_source/`:

| File | Type | What |
|---|---|---|
| `fire.json` | `block` | fire and soul fire |
| `lava.json` | `block` | lava and lava cauldrons |
| `campfire.json` | `block` | lit campfires |
| `torch.json` | `block` | torches and soul torches |
| `flint_and_steel.json` | `item_use` | flint and steel |
| `lightning.json` | `entity` | lightning bolts |
| `explosion.json` | `explosion` | explosions |
| `tagged.json` | `block` | `#zas:ignition_sources`, which holds the [igniter](Igniter) |
| `redstone_spark.json` | `spark` | **Off.** Redstone wire, torches, repeaters, comparators, levers, buttons and pressure plates |

To turn torches off, ship `data/zas/zas/ignition_source/torch.json` holding `{"enabled": false}`. To turn the redstone spark on, ship a copy of `redstone_spark.json` with `"enabled": true`.

## Reactions

Gas reactions are data. Each file defines one:

```
data/<namespace>/zas/reaction/<path>.json   →   reaction id <namespace>:<path>
```

```json
{
  "reactants": { "zas:methane": 1, "zas:oxygen": 2 },
  "products": { "zas:carbon_dioxide": 1, "zas:water_vapor": 2 },
  "enthalpy": -802000,
  "requires_ignition": true,
  "flammability": {
    "fuel": "zas:methane",
    "lower": 0.05,
    "upper": 0.15,
    "autoignition": 810
  }
}
```

Each mol of the reaction's *extent* consumes the reactants' coefficients in mol, makes the products', and releases −`enthalpy` J into the gas.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `type` | string | no | `zas:standard` (default), or a reaction type a mod implements in code |
| `reactants` | object | for `zas:standard` | Gas id → mol per mol of extent, above 0. At least one |
| `products` | object | no | Gas id → mol per mol of extent, above 0 |
| `enthalpy` | number | for `zas:standard` | ΔH in J per mol of extent. Negative releases heat |
| `min_temperature`, `max_temperature` | number | no | K. Default 0 and none |
| `concentrations` | list | no | `{"gas", "min", "max"}`: the gas's mole fraction must be in range |
| `catalysts` | list | no | `{"gas", "min"}`: the gas must be present, at least at `min`, and isn't consumed |
| `requires_ignition` | boolean | no | Whether it needs an ignition source in or next to the cell. Default false |
| `flammability` | object | no | `fuel`, `lower` and `upper` (mole fractions at 298 K, widening above it) and optional `autoignition` (K). A reaction with these is a fire, so it also needs the fire oxygen threshold, or only the 10 kPa floor at or above its autoignition |
| `rate` | object | no | `per_second`, `activation_energy` (J/mol, default 0) and `reference_temperature` (K, default 298.15). Without one, it goes as far as its reactants allow in one step. Not allowed with `requires_ignition` |
| `incomplete_combustion` | object | no | Another `reactants`, `products` and `enthalpy`, blended in by the share of carbon that forms CO at low O₂ |
| `parameters` | any | no | Passed to a code type |
| `sources` | object | no | Citations. Not read by the game |

**How reactions run:**

- **Conditions are read at the start of a step** from the whole mixture.
- **Flammability limits widen with heat.** Above 298 K, `lower` falls and `upper` rises by 0.75 · (T − 298) / ΔH꜀ percentage points, ΔH꜀ being the heat released per mole of fuel in kcal/mol. `lower` stops at 0.1 %.
- **Without `requires_ignition`,** a reaction runs in every zone each atmos tick. With a `rate`, a step of *dt* seconds goes 1 − e^(−k·dt) of the way, with k from the Arrhenius equation at the zone's temperature.
- **With `requires_ignition`,** a reaction burns only where a fire or a container's gas is: 375 L of the gas per second, at an ignition source or at or above its autoignition temperature.
- **Competing reactions share.** Each is scaled back by the scarcest of its reactants.
- **The heat goes into the gas.**

**Shipped:**

| File | Reaction | Enthalpy | Limits at 298 K | Autoignition |
|---|---|---|---|---|
| `hydrogen_combustion.json` | H₂ + ½ O₂ → H₂O | −242 kJ/mol | 4–75 % H₂ | 858 K |
| `methane_combustion.json` | CH₄ + 2 O₂ → CO₂ + 2 H₂O | −802 kJ/mol | 5–15 % CH₄ | 810 K |
| `carbon_monoxide_combustion.json` | CO + ½ O₂ → CO₂ | −283 kJ/mol | 12.5–74 % CO | 882 K |
| `nitrous_oxide_decomposition.json` | N₂O → N₂ + ½ O₂, above 850 K, no ignition needed | −82.05 kJ/mol | | |

- Methane's incomplete form is CH₄ + 1.5 O₂ → CO + 2 H₂O, −519 kJ/mol. Below an O₂ fraction of 0.18 a share of the carbon burns this way, all of it at 0.14.
- N₂O decomposes at about 1 % a second at 1,000 K, and much faster above.
- A pack replaces a shipped reaction with a file of the same id. It can't remove one except by replacing it with one whose conditions never hold.

**Reaction types in code.** A mod registers one with `Reactions.registerType(id, type)` during setup, and a definition names it in `type` with its `parameters`. The definition's conditions still decide whether it runs, so `reactants`, `products`, `enthalpy`, `rate` and `incomplete_combustion` aren't allowed with it. See the [API guide](API-Guide).

**In JEI and EMI.** The server sends its reactions to each player when they join and after `/reload`, and [JEI and EMI](JEI-and-EMI) show each as a page. A code type's page shows its type id and its conditions. `parameters` and `sources` stay on the server.
