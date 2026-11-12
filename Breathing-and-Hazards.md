# Breathing and hazards

Players and most mobs breathe the air at their eyes. Bad air hurts them in five ways: too little oxygen, toxic gas, pressure too low or too high, and temperature. Rushing air throws them about: see [Airflow](Airflow).

The [HUD](HUD-and-Sounds) warns you before any of these hurt.

## Who's affected

- Players, and mobs that breathe.
- **Not:** the ender dragon, the wither, iron golems and snow golems, or players in creative or spectator.
- Breathing mobs don't spawn naturally where the air would kill them.

Each living thing is checked every 2 seconds.

## Oxygen

You need 16 kPa of O₂ in your breath. Normal air has 21.3.

Below that, your air bubbles turn grey and drain, faster the less O₂ there is. When they're gone you take 2 HP a second. They refill as they do after swimming.

| O₂ in the breath | Air lasts |
|---|---|
| 12 kPa | 60 s |
| 8 kPa | 30 s |
| 0 (vacuum) | 15 s |

In a [zone](Zones-and-Pressure), breathing turns O₂ into CO₂: about 1 mol an hour each. In a sealed 27-block zone, one player takes the O₂ from 21.3 to 16 kPa in about 58 hours. Plants put O₂ back: see [Gases](Gases#plants). Open air never runs out.

## Toxic gases

Measured as partial pressure in the breath.

| Gas | At | Effect |
|---|---|---|
| CO₂ | 5 kPa | HUD warning |
| CO₂ | above 10 kPa for 12 s | Slowness, Mining Fatigue, Weakness |
| CO₂ | above 10 kPa for 60 s | The same, and 1 HP/s |
| N₂O | 0.15 kPa | Nausea |
| N₂O | 1 kPa | Slowness, Mining Fatigue, Weakness |
| N₂O | 5 kPa | Unconscious: Blindness as well. No damage |
| CO | 0.005 kPa | HUD warning |
| CO | 0.12 kPa | Nausea, Weakness, 0.5 HP/s |
| CO | 1.28 kPa | Unconscious, 2 HP/s |

A [gas mask](Masks) filters CO and N₂O. Nothing filters CO₂: get out, or breathe from a tank.

With Mekanism installed, chlorine, hydrogen chloride and sulfur dioxide are toxic too, in far smaller amounts, and a gas mask filters them: see [Mekanism](Mekanism#toxic-gases).

## Pressure

| Pressure you feel | Effect |
|---|---|
| Below 20 kPa | **Decompression:** 1 HP/s |
| 20 to 550 kPa | Safe |
| 550 kPa and up | **Barotrauma:** 1 HP/s at 825 kPa, 2 HP/s at 1,100 kPa and up |

A suit changes the pressure you feel: see [How protection adds up](Suits-and-Internals#how-protection-adds-up).

## Temperature

Only the worst tier applies.

| Air temperature | Damage |
|---|---|
| Below 120 K | Frostbite, 2 HP/s |
| Below 200 K | Frostbite, 1 HP/s |
| Below 220 K | Frostbite, 0.5 HP/s |
| 220 to 360 K | Safe |
| Above 360 K | Burns, 1 HP/s |
| Above 400 K | Burns, 2 HP/s |
| Above 1,000 K | Burns, 4 HP/s |

## In vacuum, unprotected

Decompression and deep cold together: 3 HP a second, and your air runs out after 15 seconds.

## Damage

Atmospheric damage ignores armour points, doesn't knock you back and isn't held off by the hit cooldown. Only worn protection helps. Airflow impact is the exception: it's a blow, and armour works.
