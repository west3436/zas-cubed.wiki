# Jade

With [Jade](https://modrinth.com/mod/jade) installed, looking at an atmospherics device shows what is in it, without opening anything. Nothing is needed but both mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | Jade 15.1.6 and newer 15.x, for Minecraft 1.21.1 |
| Any other Jade | The readouts stay off, with one warning in the log. Both mods still run |
| No Jade | Nothing of the adapter loads |

Jade has to be on the server too, as for any of its readouts that come from the server. On a server without it, Jade shows the block's name and nothing more.

A device with a [label](Labels) shows the label as its name.

## What you see

Under the block's name, in the units you chose in the [client config](Client-Configuration):

| | |
|---|---|
| Gauge and a number | Pressure. A pump, filter or mixer has a line for each port, led by an arrow in, an arrow out or a tee for the side; a tank's line is led by the tank; a thermoelectric generator's are orange for hot and blue for cold |
| Thermometer and a number | Temperature. Missing where there is no gas |
| Bar | Each gas's share, in the colours of the device windows |
| Gas lines | Each gas's share in percent. At most four gases, and none under 0.5 % |
| rpm and FE/t | A gas turbine's speed, and the power it or a thermoelectric generator makes now |

## What each block reads

| Looking at | It shows |
|---|---|
| [Pipe](Pipe), [end cap](Pipe-End-Cap), [manual valve](Manual-Valve), [redstone valve](Redstone-Valve), [connector port](Connector-Port), [radiator pipe](Radiator-Pipe), [adaptor](Radiator-Adaptor), [heat exchanger](Heat-Exchanger), a [gas turbine](Gas-Turbine)'s compressor | Its [network](Pipe-Networks)'s gas: pressure, temperature, gases. A shut valve reads its own body |
| [Vent](Vent), [scrubber](Scrubber), [passive vent](Passive-Vent) | The network it is on, as a pipe |
| [Canister](Canister) | Its gas |
| [Large gas tank](Large-Gas-Tank), either half | Its gas |
| [Portable pump](Portable-Pump), [portable scrubber](Portable-Scrubber) | The gas in its tank |
| [Pressure pump](Pressure-Pump), [volume pump](Volume-Pump), a [thermoelectric generator](Thermoelectric-Generator)'s circulator | Pressure and temperature at the inlet and at the outlet, a line each |
| [Filter](Filter), [mixer](Mixer) | Pressure and temperature at each of the three ports: in, out, side |
| [Water electrolyzer](Water-Electrolyzer) | Pressure and temperature at the oxygen outlet and at the hydrogen outlet, marked by the gas's colour |
| [Tank holder](Tank-Holder) | The tank your next click takes: pressure, temperature, gases |
| [Tank transfer valve](Tank-Transfer-Valve) | Each fitted tank's pressure and temperature. With one tank, its gases too |
| [Area air controller](Area-Air-Controller) | The room's pressure and temperature, while it has power |
| [Air sensor](Air-Sensor) | The pressure it reads |
| [Gauge](Gauge) | What it is on, as one body of gas: pressure, temperature, gases. On a pump, filter or mixer, the port it reads |
| [Airlock controller](Airlock-Controller) | Its chamber's pressure, once a chamber sensor is linked |
| [Heater](Heater), [air conditioner](Air-Conditioner) | The room's temperature, while switched on. Nothing in the open air |
| [Thermoelectric generator](Thermoelectric-Generator) | Its hot and its cold gas as they come in, pressure and temperature, and its FE/t, while switched on |
| [Gas turbine](Gas-Turbine) | Its chamber's pressure and temperature, its exhaust's pressure, its rpm and its FE/t |
| A gas turbine's controller | The chamber, rpm and FE/t of the turbine it links |
| [Gas miner](Gas-Miner) | The room's pressure and the gas it makes, while switched on |
| Anything else, or the air | Nothing |

Jade doesn't read the air. A room's gases, and anything Jade leaves out, are for the [atmos analyzer](Atmos-Analyzer).

## Settings

None of ZAS³'s. Jade's own **Plugin Settings** have one switch under ZAS³ Atmospherics, **Device Readouts**, which turns the readout off for you.
