# HUD and sounds

## The HUD

A column of alert icons at the right edge of the screen. It appears when:

- any reading is at warning or worse, or
- you wear a mask or helmet that seals your breathing, or
- you hold an [atmos analyzer](Atmos-Analyzer).

F1 hides it with the rest of the HUD. The [client config](Client-Configuration) can move it to the left edge, up or down, or turn it off.

| Reading | Icons | Warning | Danger (flashing) |
|---|---|---|---|
| Low pressure | <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/pressure_low_warning.png" width="32" height="32" alt=""> <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/pressure_low_danger.png" width="32" height="32" alt=""> | Below 50 kPa | Below 20 kPa |
| High pressure | <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/pressure_high_warning.png" width="32" height="32" alt=""> <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/pressure_high_danger.png" width="32" height="32" alt=""> | Above 325 kPa | 550 kPa and up |
| Oxygen in your breath | <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/oxygen.png" width="32" height="32" alt=""> | Below 19.8 kPa | Below 16 kPa |
| Cold | <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/temperature_cold_warning.png" width="32" height="32" alt=""> <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/temperature_cold_danger.png" width="32" height="32" alt=""> | Below 240 K | Below 220 K |
| Heat | <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/temperature_hot_warning.png" width="32" height="32" alt=""> <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/temperature_hot_danger.png" width="32" height="32" alt=""> | Above 340 K | Above 360 K |
| Toxins | <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/toxins.png" width="32" height="32" alt=""> | A gas's first threshold | A threshold that disables or hurts |

Readings are what reaches you through your suit and mask. In another mod's breathable area, such as an [Ad Astra](Ad-Astra#oxygen-distributors) oxygen distributor's, they are that area's air. Holding the analyzer shows all four, with safe ones in white. A warning or danger reading of a toxic gas under 0.1 of your pressure unit is written to two significant figures, such as `Chlorine 0.0020 kPa`.

Above the icons, an **internals row** shows whether [internals](Suits-and-Internals#internals) are off <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/internals_off.png" width="32" height="32" alt="">, on <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/internals_on.png" width="32" height="32" alt=""> or failing <img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/hud/internals_failing.png" width="32" height="32" alt="">, and the tank's pressure.

The row also reads on while you breathe from another mod's gear that needs no internals key: [Mekanism](Mekanism#scuba-gear)'s scuba gear or an [Ad Astra](Ad-Astra#suit-oxygen) suit.

The HUD updates up to 4 times a second. Units follow your [client config](Client-Configuration).

## Particles

Rushing air shows as pale grey wisps through the opening, within 32 blocks. Minecraft's Particles setting thins them out.

Gas itself is invisible.

## Sounds

| Subtitle | When |
|---|---|
| Air hisses | Air rushing through an opening, within 16 blocks |
| Wind rushes | A strong flow, with the hiss |
| Gas fire burns | A [gas fire](Fire#gas-fires) |
| Gas ignites | A gas mixture lighting |

Devices and alarms have their own sounds: controller alarms, the [fire alarm](Fire-Alarm), airlocks, pumps and tanks.

**In thin air, ZAS³'s own sounds fade.** They're silent at 1 kPa or less and full from 50 kPa. Vanilla sounds don't change.
