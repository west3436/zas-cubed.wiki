# Datapack: life support

## Hazard profiles

A gas's hazard profile says how it harms anything that breathes it. Each file holds one gas's profile, keyed by the gas id:

```
data/<namespace>/zas/hazard_profile/<path>.json   →   gas <namespace>:<path>
```

So `data/zas/zas/hazard_profile/carbon_dioxide.json` is CO₂'s. Replace a shipped one with a file at the same path. `"thresholds": []` makes the gas harmless.

```json
{
  "thresholds": [
    { "partial_pressure": 5 },
    { "partial_pressure": 10, "above": true, "duration": 12, "effect_level": "incapacitated" },
    { "partial_pressure": 10, "above": true, "duration": 60, "effect_level": "incapacitated", "damage": 1 },
    { "partial_pressure": 20, "effects": [{ "id": "minecraft:poison", "amplifier": 1 }] }
  ]
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `thresholds` | list | yes | In any order |
| `partial_pressure` | number | yes | The gas's partial pressure in the breath, in kPa, at or above which it applies |
| `above` | boolean | no | `true`: strictly above. Default `false` |
| `duration` | number | no | Seconds the gas must stay at the threshold first. Default 0 |
| `effect_level` | string | no | `impaired`, `incapacitated` or `unconscious` |
| `effects` | list | no | Other effects: `{"id", "amplifier"}`, amplifier 0 (level I, default) to 255 |
| `damage` | number | no | HP per second while it applies. Default 0 |

- **At each breath check** (every 2 s by default), every threshold the gas reaches, and has reached for its duration, applies. The duration starts again once the gas drops below.
- **Effects add up;** an effect from several thresholds takes the highest amplifier. They last a second past the next check. Nausea lasts three seconds more than that and Blindness one more, which the game needs to show them in full.
- **Damage:** a gas deals the highest damage among its thresholds that apply. Different gases add up.
- **A threshold with nothing in it** harms nothing. The [HUD](HUD-and-Sounds) warns at it.
- **A room keeps its zone** while a gas in it and the same gas in the open air are on different sides of any threshold, or of half the lowest, and more than 5 % apart. Where the open air has none of the gas, that's from half the lowest threshold up. Below that, a sealed room whose air otherwise matches the open air turns back into open air after [`sealed_zone_dissolve_seconds`](Server-Configuration), and the trace goes. An opened room [vents](Zones-and-Pressure#venting) down to that first.
- **Rooms joined by an open door share a gas** while they are on different sides of any of those levels and more than 5 % apart.
- **A profile for a gas the server doesn't have** loads and never applies.

**Effect levels:**

| Level | Effects |
|---|---|
| `impaired` | Nausea, Weakness |
| `incapacitated` | Slowness IV, Mining Fatigue III, Weakness II |
| `unconscious` | Incapacitated, plus Blindness |

**Shipped profiles** (partial pressures in the breath):

| Gas | Threshold | Effect |
|---|---|---|
| CO₂ | 5 kPa | Warning |
| CO₂ | above 10 kPa for 12 s | Incapacitated |
| CO₂ | above 10 kPa for 60 s | Incapacitated, 1 HP/s |
| N₂O | 0.15 kPa | Nausea |
| N₂O | 1 kPa | Incapacitated |
| N₂O | 5 kPa | Unconscious, no damage |
| CO | 0.005 kPa (50 ppm) | Warning |
| CO | 0.12 kPa (1,200 ppm) | Impaired, 0.5 HP/s |
| CO | 1.28 kPa (12,800 ppm) | Unconscious, 2 HP/s |

The other built-in gases harm only by leaving too little O₂. With Mekanism installed, chlorine, hydrogen chloride and sulfur dioxide have profiles too: see [Mekanism](Mekanism#toxic-gases).

A hazard that needs code, such as a dose that builds up, is a hazard handler: from a mod through the [API](API-Guide#a-hazard-of-your-own), or from a pack's script with [KubeJS](KubeJS#a-hazard-of-your-own).

## Protection

Worn items can protect against pressure and temperature, seal the breathing for internals, filter toxic gas and resist airflow. An item gets this from its own code or, without that, from protection data:

```
data/<namespace>/zas/protection/<name>.json
```

```json
{
  "items": ["mymod:pressure_helmet", "#mymod:pressure_suit"],
  "min_pressure_kpa": 0,
  "max_pressure_kpa": 101.325,
  "min_temperature_k": 0,
  "max_temperature_k": 500,
  "sealed_breathing": true,
  "gas_filtering": false,
  "airflow_resistance": 0
}
```

| Field | Default | Meaning |
|---|---|---|
| `items` | required | Item ids, and item tags with a leading `#` |
| `min_pressure_kpa` | 101.325 | The lowest pressure it protects against, 0 to 101.325. The default protects against no low pressure |
| `max_pressure_kpa` | 101.325 | The highest, at least 101.325 |
| `min_temperature_k` | 293.15 | The lowest temperature, 0 to 293.15 |
| `max_temperature_k` | 293.15 | The highest, at least 293.15 |
| `sealed_breathing` | `false` | Whether it seals the breathing, which internals need, in the head slot. It also shows the HUD there |
| `gas_filtering` | `false` | Whether it filters the `#zas:toxic` gases out of the breath, in the head slot |
| `airflow_resistance` | 0 | How much it resists airflow's push, 0 to 1 |

How the slots add up is on [Suits and internals](Suits-and-Internals#how-protection-adds-up). An item's own code wins over data. An item rated by data can still be a tank for internals from code: see the [API guide](API-Guide#suits-and-life-support). A file naming the item wins over one naming a tag. Between files of the same kind, the first in id order wins, with a warning for the other.

**Shipped:** `vanilla_armor.json` gives every vanilla armor piece, and the turtle shell, heat protection up to 400 K. No cold or pressure protection and no seal.

With [Mekanism](Mekanism#changing-it-with-a-datapack) or [Ad Astra](Ad-Astra#the-data-pack) installed, a built-in pack rates the MekaSuit, or Ad Astra's three suits.

## Damage types

Each hazard deals its own damage type, in `data/zas/damage_type/`:

| Damage type | When | Death message |
|---|---|---|
| `zas:hypoxia` | An empty air meter, 2 HP/s | *Steve ran out of oxygen* |
| `zas:toxic_gas` | A hazard profile's damage | *Steve breathed toxic gas* |
| `zas:decompression` | Effective pressure below 20 kPa, 1 HP/s | *Steve was exposed to vacuum* |
| `zas:barotrauma` | Effective pressure at or above 550 kPa, up to 2 HP/s | *Steve was crushed by the pressure* |
| `zas:frostbite` | Below the comfort band, 0.5 to 2 HP/s | *Steve froze in the cold air* |
| `zas:burns` | Above the comfort band, 1 to 4 HP/s | *Steve was burned by the hot air* |
| `zas:airflow_impact` | Thrown against a block by airflow | *Steve was thrown by rushing air* |

All but airflow impact bypass armor (worn protection stands in for it), skip the damage cooldown and deal no knockback. Airflow impact is a blow, so armor and the cooldown apply.

The tags that choose who breathes, who is immune and how airflow moves things are on [Tags](Datapack-Tags#entity-type-tags).
