# Automation

*Not in 1.2.0. Arrives with the next release.*

Redstone can stop a device, a comparator reads how full a container is, and the [gauge](Gauge) and the [air sensor](Air-Sensor) give a comparator what they read. With [CC: Tweaked](CC-Tweaked), a computer reads and sets all of it.

## Redstone setting

These devices have a **Redstone** row in their window: the [pressure pump](Pressure-Pump), [volume pump](Volume-Pump), [filter](Filter), [mixer](Mixer), [water electrolyzer](Water-Electrolyzer), [vent](Vent), [scrubber](Scrubber), [heater](Heater), [air conditioner](Air-Conditioner), [portable pump](Portable-Pump), [portable scrubber](Portable-Scrubber), [generator](Generator), [thermoelectric generator](Thermoelectric-Generator) core, [gas turbine](Gas-Turbine) controller and [gas miner](Gas-Miner).

| Mode | It runs |
|---|---|
| Ignored | As if there were no redstone. Where every device starts |
| High | Only while it gets a signal |
| Low | Only while it gets none |

- **Redstone only stops a device.** It never switches one on and never changes a setting: a device that is off stays off.
- A stopped device shows **Held by redstone** and draws no power. The red dot by the buttons lights while it gets a signal.
- A vent or scrubber under an [area air controller](Area-Air-Controller)'s orders runs only if the orders and the setting both let it. Its redstone row still works.
- A held generator keeps the piece of fuel it was burning, half burnt.
- A held thermoelectric generator core makes nothing; its circulators pass their gas on their own. A held gas turbine controller is as if switched off: its compressor releases nothing and the shaft runs down. A held gas miner adds nothing but still reads its room.
- A signal counts from any side, as for a piston. A device reads it once a second; a new setting reads at once.

These have no setting:

| Device | |
|---|---|
| [Redstone valve](Redstone-Valve), [igniter](Igniter), [airlock](Airlock), [firelock](Firelock) | Redstone works them already |
| [Area air controller](Area-Air-Controller) | It gives a signal and takes none |
| [Recharger](Recharger) | No window. A comparator reads its battery |
| [Passive vent](Passive-Vent) | No power and no switch. Put a redstone valve before it |
| [Tank transfer valve](Tank-Transfer-Valve) | Redstone never sets it off |
| Circulator | Passive: no power and no switch |
| Gas turbine and compressor | Their controller has it |

## Comparators

A comparator behind a container reads how full it is: 0 only when empty, at least 1 with anything in it, 15 when more than 14/15 full.

| Block | Full at |
|---|---|
| [Canister](Canister), [large gas tank](Large-Gas-Tank) (either half) | 9,120 kPa, where it ruptures. 15 is about to fail |
| [Portable pump](Portable-Pump), [portable scrubber](Portable-Scrubber) | 50 atm in its store |
| [Heater](Heater), [air conditioner](Air-Conditioner), [recharger](Recharger) | Its battery's capacity. 0 with no battery |
| [Water electrolyzer](Water-Electrolyzer) | 4,000 mB of water |
| [Generator](Generator) | 8,000 FE |
| [Tank holder](Tank-Holder) | 10 tanks |
| [Thermoelectric generator](Thermoelectric-Generator) core, [gas turbine](Gas-Turbine) controller | 100,000 FE. Not the circulators, turbine or compressor |
| [Gas miner](Gas-Miner) | Its room at its target. 0 while off |

A reader gives where its dial points, 0 at rest and 15 at the top:

| Block | Scale |
|---|---|
| [Gauge](Gauge) | Its needle, on its dial's scale |
| [Air sensor](Air-Sensor) | Pressure 0 to 2 atm, so a room at 1 atm reads 8. Temperature 0 to 1,000 K. A gas's share 0 to 100 % |

**Sneak and use an air sensor** with an empty hand to turn it to the next reading; the action bar names it. It reads linked or not.

## Computers

Every device with a redstone setting has `getRedstoneMode()` and `setRedstoneMode(mode)`, with `ignored`, `high` or `low`.

These also have a peripheral:

| Type | Methods |
|---|---|
| `zas_gauge` | `getPressure()`, `getTemperature()`, `getContents()`, `getReading()`, `setReading(reading)`, `getValue()`, `getSignal()` |
| `zas_air_sensor` | `getPressure()`, `getTemperature()`, `getGases()`, `getStatus()`, `getController()`, `getReading()`, `setReading(reading)`, `getValue()`, `getSignal()` |
| `zas_large_gas_tank` | `getPressure()`, `getTemperature()`, `getAmount()`, `getContents()` |
| `zas_tank_holder` | `getCount()`, `getCapacity()`, `getTanks()` |
| `zas_recharger` | `getState()`, `hasBattery()`, `getEnergy()`, `getEnergyCapacity()`, `isPowered()` |
| `zas_igniter` | `hasSignal()`, `isSparking()`, `isPowered()` |
| `zas_fire_alarm` | `getState()`, `isTriggered()`, `isPowered()` |
| `zas_firelock` | `isOpen()`, `isAlarmed()`, `isClosedByAlarm()`, `getLockdown()` |
| `zas_tank_transfer_valve` | `isValveOpen()`, `getTimer()`, `getTanks()` |

See [CC: Tweaked](CC-Tweaked#gauge-and-air-sensor) for what each returns.

```lua
-- Run the scrubber only while the room has more than 0.1 % CO2.
local sensor = peripheral.find("zas_air_sensor")
local scrubber = peripheral.find("zas_scrubber")
sensor.setReading("carbon_dioxide")
while true do
  scrubber.setMode((sensor.getValue() or 0) > 0.001 and "scrub" or "off")
  sleep(5)
end
```
