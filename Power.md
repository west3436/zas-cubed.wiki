# Power

ZAS³ machines run on FE, the power most tech mods use. **There are no cables.** Power reaches devices through controllers.

## How it flows

```
Generator ──► Area air controller ──► every device in its room, and every device linked to it
   (or any FE source)       ▲
                            │
         Central atmospherics controller (optional)
```

1. **A source** sits against an [area air controller](Area-Air-Controller) or a [central atmospherics controller](Central-Atmospherics-Controller). A [generator](Generator), [thermoelectric generator](Thermoelectric-Generator) or [gas turbine](Gas-Turbine)'s controller works, or any other mod's FE block.
2. **The area air controller** pays its devices from its store each second. A device counts if it's in the controller's room, or linked with the [multitool](Multitool).
3. **A central controller,** if you have one, tops up every area air controller in range.

A device with no controller has no power, even right next to a generator.

## Who gets paid first

When a controller runs short, it pays in this order:

| Order | Devices |
|---|---|
| 1. Life support | [Vents](Vent), [scrubbers](Scrubber), [fire alarms](Fire-Alarm), [airlock controllers](Airlock-Controller) |
| 2. Gas handling | [Pressure pumps](Pressure-Pump), [volume pumps](Volume-Pump), [filters](Filter), [mixers](Mixer) |
| 3. Auxiliary | [Igniters](Igniter), [rechargers](Recharger), [water electrolyzers](Water-Electrolyzer) |

If a group can't be paid in full, the groups after it get nothing. A device that loses power stops within 2 seconds.

## Batteries

The [heater](Heater), [air conditioner](Air-Conditioner), [portable pump](Portable-Pump) and [portable scrubber](Portable-Scrubber) run only on [batteries](Batteries). Controllers never power them. Charge batteries on a [recharger](Recharger).

## No power needed

[Airlocks](Airlock), [firelocks](Firelock), [air sensors](Air-Sensor), [passive vents](Passive-Vent), valves, pipes, [canisters](Canister) and the [generator](Generator) itself.

The [redstone valve](Redstone-Valve) needs only redstone.

## Power use

| Device | FE/t |
|---|---|
| [Area air controller](Area-Air-Controller) | 5 |
| [Central atmospherics controller](Central-Atmospherics-Controller) | 5 |
| [Vent](Vent) | 10 |
| [Scrubber](Scrubber) | 15; 30 in Panic |
| [Pressure pump](Pressure-Pump), [volume pump](Volume-Pump), [filter](Filter), [mixer](Mixer) | 20 each |
| [Igniter](Igniter) | 20 |
| [Recharger](Recharger) | 40 |
| [Water electrolyzer](Water-Electrolyzer) | 80 |
| [Fire alarm](Fire-Alarm) | 1 |
| [Airlock controller](Airlock-Controller) | 1, plus its vents |
| [Heater](Heater), [air conditioner](Air-Conditioner) | Up to 60, from a battery |
| [Portable scrubber](Portable-Scrubber) | 15, from a battery |
| [Portable pump](Portable-Pump) | 20, from a battery |

| Store | FE |
|---|---|
| Area air controller | 10,000 |
| Central atmospherics controller | 100,000 |
| Generator | 8,000 |
| Thermoelectric generator, turbine controller | 100,000 |

A server can change all of these: see [Server configuration](Server-Configuration).
