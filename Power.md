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

## Other mods' power

ZAS³ powers its devices under **SS13 Framework**'s power rules, which ZAS³ includes, so another mod built on the framework can power them too: an APC, for one, powers every powered device in its area, ZAS³'s among them.

A device takes its power from one source at a time, the strongest that will pay for it:

| Source | Strength |
|---|---|
| An [airlock controller](Airlock-Controller), for its vents | Strongest |
| Another mod's APC, for the devices in its area | Middle |
| An [area air controller](Area-Air-Controller) | Backup |

- **Power and orders are apart.** An area air controller goes on running a vent or scrubber an APC powers: its mode, its alarm and its thermostat still apply. It just doesn't pay for that device, and its Parts tab lists it as **By another**.
- **It asks for less.** A [central atmospherics controller](Central-Atmospherics-Controller) tops an area air controller up only for the devices it still pays for.
- **It takes back over.** When the APC goes, or stops paying, the area air controller pays for the device again at its next step, so the device never goes without.
- **Nothing is paid twice.** Only the source holding a device pays for it. Of two area air controllers that cover a device, the first to reach it holds it, and gives it its orders too.

## Who gets paid first

When a controller runs short, it pays in this order:

| Order | Devices | Channel and priority |
|---|---|---|
| 1. Life support | [Vents](Vent), [scrubbers](Scrubber), [fire alarms](Fire-Alarm), [airlock controllers](Airlock-Controller) | Environment, high |
| 2. Gas handling | [Pressure pumps](Pressure-Pump), [volume pumps](Volume-Pump), [filters](Filter), [mixers](Mixer) | Environment, normal |
| 3. Auxiliary | [Igniters](Igniter), [rechargers](Recharger), [water electrolyzers](Water-Electrolyzer) | Equipment, normal |

If a group can't be paid in full, the groups after it get nothing. A device that loses power stops within 2 seconds.

The channel and priority are SS13 Framework's names for the same order, which an APC from another mod also follows. An APC that switches its environment or equipment channel off cuts the devices on it.

## Batteries

The [heater](Heater), [air conditioner](Air-Conditioner), [portable pump](Portable-Pump) and [portable scrubber](Portable-Scrubber) run only on [batteries](Batteries). Controllers never power them, and nor does an APC. Charge batteries on a [recharger](Recharger).

The batteries are SS13 Framework's: see [Batteries](Batteries).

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
| Area air controller | 10,000, or a second of what its devices need if that is more |
| Central atmospherics controller | 100,000 |
| Generator | 8,000 |
| Thermoelectric generator, turbine controller | 100,000 |

A server can change all of these: see [Server configuration](Server-Configuration).
