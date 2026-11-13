# CC: Tweaked

*Not in 1.0.0. Arrives with the next release.*

With [CC: Tweaked](https://modrinth.com/mod/cc-tweaked) installed, every atmospherics device that has a window is a peripheral, sixteen types in all. A computer reads what the window shows, changes what the window can change, and hears when an [area air controller](Area-Air-Controller)'s room is breached or catches fire. Tools are not: the [tank transfer valve](Tank-Transfer-Valve) and the [atmos analyzer](Atmos-Analyzer) have no peripheral.

Nothing is needed but both mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | CC: Tweaked 1.113.0 and newer, for Minecraft 1.21.1 |
| Older CC: Tweaked | The adapter stays off, with one warning in the log. Both mods still run |
| No CC: Tweaked | Nothing of the adapter loads |

## Attaching a computer

Either:

- Put the computer against the device. The peripheral's name is the side: `peripheral.wrap("left")`.
- Put a wired modem on or against the device, right-click the modem, and cable it to the computer. The chat shows the name, such as `zas_vent_0`.

`peripheral.find("zas_vent")` finds every vent a computer can reach.

Any of the [central controller](Central-Atmospherics-Controller)'s four blocks is its peripheral.

## Rules for every device

| | |
|---|---|
| Pressure | kPa |
| Temperature | K |
| Amount of gas | mol |
| Flow | L/s |
| Power | FE |
| Water | mB |
| Time | s |
| A gas | Its id as text: `"zas:oxygen"` |
| A gas tag | Its id after a `#`: `"#zas:toxic"` |
| A position | A table: `{ x = 10, y = 64, z = -3 }` |
| A mode or state | A lower-case word: `"siphon"` |
| No reading | `nil` |

A setter takes any value in its range, not only the window's steps. Outside the range it raises an error that names the range, and nothing changes:

```
target pressure must be 0 to 4500 kPa
mode must be one of: off, blow, siphon
```

What the window refuses a player, the peripheral refuses a computer. A computer can't move items: batteries, tanks and fuel are put in by hand.

## Devices

### Canister

`zas_canister`. See [Canister](Canister).

| Method | Returns or does |
|---|---|
| `getPressure()` | Its pressure, kPa |
| `getAmount()` | The gas it holds, mol |
| `getContents()` | Mol of each gas, by gas id: `{ ["zas:oxygen"] = 30 }` |
| `isOnPort()` | Whether it stands on a connector port |
| `isValveOpen()` | Whether its valve is open |
| `setValveOpen(open)` | Opens or shuts the valve |
| `getReleasePressure()` | The pressure it releases to, kPa |
| `setReleasePressure(kPa)` | 10 to 1013 |

### Vent

`zas_vent`. See [Vent](Vent).

| Method | Returns or does |
|---|---|
| `getMode()` | `off`, `blow` or `siphon` |
| `setMode(mode)` | One of those |
| `getState()` | What it did last: `off`, `moving`, `waiting`, `network_empty`, `room_empty`, `network_bound` or `room_bound` |
| `getNetworkPressure()` | Its pipe network's pressure, kPa |
| `getExternalBound()` | The room pressure it works to, kPa |
| `setExternalBound(kPa)` | 0 to 5066 |
| `getInternalBound()` | The network pressure it works to, kPa |
| `setInternalBound(kPa)` | 0 to 5066 |
| `isPowered()` | Whether it has power |
| `isControlled()` | Whether an area air controller orders it |
| `getController()` | That controller's position, or `nil` |

While an area air controller orders it, every setter raises `an area air controller controls this vent`.

### Scrubber

`zas_scrubber`. See [Scrubber](Scrubber).

| Method | Returns or does |
|---|---|
| `getMode()` | `off`, `scrub`, `siphon` or `panic` |
| `setMode(mode)` | One of those |
| `getState()` | What it did last: `off`, `moving`, `waiting`, `nothing` or `stalled` |
| `getNetworkPressure()` | Its pipe network's pressure, kPa |
| `getScrubbed()` | Each gas and gas tag its window offers, and whether it scrubs it: `{ ["zas:carbon_dioxide"] = true, ["#zas:toxic"] = false }` |
| `setScrubbed(option, scrubbed)` | Scrubs one of those, or stops |
| `isPowered()` | Whether it has power |
| `isControlled()` | Whether an area air controller orders it |
| `getController()` | That controller's position, or `nil` |

While an area air controller orders it, every setter raises `an area air controller controls this scrubber`. A gas or tag its window doesn't offer raises `a scrubber has no option …`.

### Pumps, filter, mixer and electrolyzer

Each has:

| Method | Returns or does |
|---|---|
| `isOn()` | Its switch |
| `setOn(on)` | Switches it |
| `getState()` | What it did last: `off`, `moving`, `input_empty`, `target_reached`, `same_network`, `rate_zero`, `side_target_reached`, `no_water` or `output_full` |
| `isPowered()` | Whether it has power |

And its own:

| Type | Method | Returns or does |
|---|---|---|
| `zas_pressure_pump` | `getInputPressure()`, `getOutputPressure()` | Each network's pressure, kPa |
| | `getTargetPressure()` | The output pressure it pumps up to, kPa |
| | `setTargetPressure(kPa)` | 0 to 4500 |
| `zas_volume_pump` | `getInputPressure()`, `getOutputPressure()` | Each network's pressure, kPa |
| | `getRate()` | The volume of its input it moves, L/s |
| | `setRate(litresPerSecond)` | 0 to 100 |
| `zas_filter` | `getInputPressure()`, `getOutputPressure()`, `getFilteredPressure()` | Each network's pressure, kPa. Filtered is the side |
| | `getTargetPressure()`, `setTargetPressure(kPa)` | The output pressure it works up to. 0 to 4500 |
| | `getFiltered()` | Each gas and gas tag its window offers now, and whether it sends it to the side |
| | `setFiltered(option, filtered)` | Filters one of those, or stops. Anything else raises `this filter has no option …` |
| `zas_mixer` | `getInput1Pressure()`, `getInput2Pressure()`, `getOutputPressure()` | Each network's pressure, kPa. Input 1 is the back, input 2 the side |
| | `getTargetPressure()`, `setTargetPressure(kPa)` | The output pressure it works up to. 0 to 4500 |
| | `getMix()` | Input 1's share, in percent. Input 2's is the rest |
| | `setMix(percent)` | A whole number, 0 to 100 |
| `zas_electrolyzer` | `getOxygenPressure()`, `getHydrogenPressure()` | Each outlet's network pressure, kPa |
| | `getWater()`, `getWaterCapacity()` | The water in its tank and what the tank holds, mB |

See [Pressure pump](Pressure-Pump), [Volume pump](Volume-Pump), [Filter](Filter), [Mixer](Mixer) and [Water electrolyzer](Water-Electrolyzer).

### Heater and air conditioner

`zas_heater` and `zas_air_conditioner`. See [Heater](Heater) and [Air conditioner](Air-Conditioner).

| Method | Returns or does |
|---|---|
| `isOn()`, `setOn(on)` | Its switch |
| `getEnergy()`, `getEnergyCapacity()` | Its battery's charge and size, FE. Both 0 with no battery |
| `getState()` | `off`, `no_battery`, `battery_empty`, `no_room`, `heating`, `cooling` or `at_setpoint` |
| `getWatts()` | The heat it moves, W. 0 unless heating or cooling |
| `getRoomTemperature()` | Its room's temperature, K. `nil` while off or with no room |
| `getSetpoint()` | The temperature it works to, K |
| `setSetpoint(kelvin)` | Heater 293 to 573. Air conditioner 73 to 293 |

### Portable scrubber and portable pump

`zas_portable_scrubber` and `zas_portable_pump`. See [Portable scrubber](Portable-Scrubber) and [Portable pump](Portable-Pump).

| Method | Returns or does |
|---|---|
| `isOn()`, `setOn(on)` | Its switch |
| `getEnergy()`, `getEnergyCapacity()` | Its battery's charge and size, FE. Both 0 with no battery |
| `getState()` | `off`, `no_battery`, `battery_empty`, `no_room`, `waiting`, `working`, `nothing_to_move`, `store_full` or `at_target` |
| `getStorePressure()` | Its store's pressure, kPa |
| `isOnTank()` | Whether it works on a tank it holds, not on the room |
| `getAirPressure()` | The pressure of what it works on, kPa. `nil` while off or with nothing |

The pump also has:

| Method | Returns or does |
|---|---|
| `getMode()` | `release` or `siphon` |
| `setMode(mode)` | One of those |
| `getTargetPressure()` | The pressure it pumps to, kPa |
| `setTargetPressure(kPa)` | 0 to 4500 |

### Generator

`zas_generator`. See [Generator](Generator). It has nothing to set.

| Method | Returns |
|---|---|
| `getFuel()` | `{ name = "minecraft:coal", count = 3 }`, or `nil` with none |
| `getBurnTime()` | How long the piece it is burning still lasts, s |
| `getBurnTotal()` | How long that piece lasts in all, s |
| `getEnergy()`, `getEnergyCapacity()` | The FE it holds and can hold |

### Area air controller

`zas_area_air_controller`. See [Area air controller](Area-Air-Controller).

| Method | Returns or does |
|---|---|
| `getStatus()` | `unpowered`, `safe`, `danger1` (warning) or `danger2` |
| `getEnergy()`, `getEnergyCapacity()` | Its buffer, FE |
| `getRoom()` | `zone` if its room is sealed, `open` if not, `unresolved` at an unloaded chunk, `nil` before it has looked |
| `getMode()` | `scrubbing`, `replacement`, `panic`, `siphon`, `cycle`, `fill` or `off` |
| `setMode(mode)` | One of those |
| `getPreset()` | `human` or `vacuum` |
| `isPresetEdited()` | Whether a threshold was changed since the preset was loaded |
| `loadPreset(name)` | Loads `human` or `vacuum`, dropping every edit |
| `getReadings()` | By reading: `{ pressure = { value = 101.3, danger = 0 }, … }`. Value in kPa, or K for `temperature`. Danger 0 to 2 |
| `getThresholds()` | By reading, then bound: `{ pressure = { min2 = 81, min1 = 91, max1 = 111, max2 = 122 }, … }`. A bound that is off is left out |
| `setThreshold(reading, bound, value)` | Sets one bound. With no value, turns it off |
| `getParts()` | A list: `{ block = "zas_atmos:vent", x = …, y = …, z = …, inZone = true, linked = false, powered = true }`. `label` is the part's [label](Labels), left out if it has none |
| `getCentral()` | The position of the central controller that claimed it, or `nil` |
| `hasBreach()`, `hasFire()` | Its two alarms, as its window shows them |

A reading is `pressure`, `temperature`, a gas id, or `others`. A bound is `min2`, `min1`, `max1` or `max2`. A reading's bounds stay in order, so a value past the next bound raises an error naming how far it can go, such as `max1 must be 273 to 343`.

A computer attached to it also gets [events](#events).

### Central atmospherics controller

`zas_central_atmos_controller`. See [Central atmospherics controller](Central-Atmospherics-Controller).

| Method | Returns or does |
|---|---|
| `getStatus()` | `unpowered`, or the worst of its area air controllers: `safe`, `danger1` or `danger2` |
| `getEnergy()`, `getEnergyCapacity()` | Its buffer, FE |
| `getRange()` | How far it reaches, chunks |
| `getMaxRange()` | The farthest the server allows, chunks |
| `setRange(chunks)` | 1 to the maximum |
| `getControllers()` | A list, one for each area air controller it has claimed: `{ x = …, y = …, z = …, pressure = 101.3, temperature = 293.2, danger = 0, powered = true, priority = "normal", contact = true }`. Pressure and temperature are left out before its first reading. `label` is the controller's [label](Labels), left out if it has none |
| `setPriority(x, y, z, priority)` | Sets that controller's zone to `critical`, `normal` or `low` |

`setPriority` for a position it hasn't claimed raises `it has no area air controller at x, y, z`.

### Airlock controller

`zas_airlock_controller`. See [Airlock controller](Airlock-Controller).

| Method | Returns or does |
|---|---|
| `getState()` | `idle`, or in a cycle `siphoning`, `blowing` or `cycling` |
| `getCycle()` | The side it cycles toward, `inner` or `outer`. `nil` while idle |
| `isPowered()` | Whether it has power |
| `getChamberPressure()`, `getInnerPressure()`, `getOuterPressure()` | Each sensor's pressure, kPa. `nil` with no reading |
| `getSlots()` | The position in each filled slot: `{ inner_door = { x = …, y = …, z = … }, … }` |
| `getDoors()` | Each linked door: `{ inner = { open = false, bolted = true }, … }` |
| `getArmed()` | The slot the multitool's next link fills, or `nil` |
| `setArmed(slot)` | Arms a slot. With no slot, disarms |
| `clear(slot)` | Empties a slot. `false` if it was empty |
| `cycle(side)` | Starts a cycle toward `inner` or `outer` |
| `stop()` | Stops a cycle. `false` if there was none |

A slot is `inner_door`, `outer_door`, `inner_sensor`, `outer_sensor` or `chamber_sensor`. `cycle` raises `it is cycling already`, `it has no power` or `it lacks a door or a sensor for that cycle`.

## Events

A computer attached to an area air controller gets an event when that controller's room:

| Event | When |
|---|---|
| `zas_zone_breached` | Gains an opening to the open air |
| `zas_zone_sealed` | Loses its last opening |
| `zas_fire_ignited` | Catches fire |
| `zas_fire_extinguished` | Has its last fire go out |

Each has four arguments: the controller's name on that computer (its side, or its name on a wired network), then the `x`, `y` and `z` of a block of the room for a breach or a sealing, or of the fire.

The events come from the room itself, so they arrive whether or not the controller has power. `hasBreach()` and `hasFire()` are the controller's own alarms, which need power, and a fire alarm for a fire.

## Example

Seal the room off and sound the alarm when it is breached:

```lua
local controller = peripheral.find("zas_area_air_controller")
print("Pressure: " .. controller.getReadings().pressure.value .. " kPa")

while true do
  local event, name, x, y, z = os.pullEvent()
  if event == "zas_zone_breached" then
    print("Breach at " .. x .. ", " .. y .. ", " .. z)
    controller.setMode("off")
    redstone.setOutput("back", true)
  elseif event == "zas_zone_sealed" then
    controller.setMode("fill")
    redstone.setOutput("back", false)
  end
end
```

## Settings

None.
