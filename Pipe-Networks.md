# Pipe networks

Pipes carry gas between devices, away from the room air. Every connected run of pipe and device ports is one **network**, holding one gas mixture that is always fully mixed.

<table>
<tr><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="48" height="48" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe_cap.png" width="48" height="48" alt=""><br><sub><a href="Pipe-End-Cap">Pipe End Cap</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/manual_valve.png" width="48" height="48" alt=""><br><sub><a href="Manual-Valve">Manual Valve</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/redstone_valve.png" width="48" height="48" alt=""><br><sub><a href="Redstone-Valve">Redstone Valve</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/connector_port.png" width="48" height="48" alt=""><br><sub><a href="Connector-Port">Connector Port</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/radiator_pipe.png" width="48" height="48" alt=""><br><sub><a href="Radiator-Pipe">Radiator Pipe</a></sub></td></tr>
<tr><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/radiator_adaptor.png" width="48" height="48" alt=""><br><sub><a href="Radiator-Adaptor">Radiator Adaptor</a></sub></td><td align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/heat_exchanger.png" width="48" height="48" alt=""><br><sub><a href="Heat-Exchanger">Heat Exchanger</a></sub></td></tr>
</table>

## Building one

- **Pipes join by themselves** on all six faces to anything that offers a connection: pipes, caps, valves, the bottom of a [connector port](Connector-Port), the underside of a [large gas tank](Large-Gas-Tank), the pipe faces of devices, and other mods' gas storage blocks.
- **Other mods' pipes and machines join a network** where a pipe would: any face of a pipe, the face a cap points at, a valve's ends, the bottom of a [connector port](Connector-Port), the underside of a [large gas tank](Large-Gas-Tank) and a device's pipe faces. Not a canister or radiator pipe. Gas they push in stops at 4,500 kPa; a shut valve passes none.
- **With Mekanism,** its tubes, tanks and machines join a network directly, and chemicals turn into gas as they cross: see [Mekanism](Mekanism#tubes-tanks-and-pipes).
- **Other mods' fluid tanks** of a gas join a network too, matched by fluid tags such as `#c:oxygen`: see [Fluid gases](Datapack-Fluid-Gases).
- **Colour doesn't separate pipes.** A dye colours a pipe, but differently coloured pipes still join. Leave a gap between parallel runs.
- **Open ends leak.** A pipe with fewer than two connections leaks into the space around it. Close it with a [pipe end cap](Pipe-End-Cap).
- **Valves split networks.** A shut [valve](Manual-Valve) makes two networks; an open one joins them.
- **[Radiator pipe](Radiator-Pipe) is separate.** It joins only radiator pipe and a [radiator adaptor](Radiator-Adaptor).

## Volumes

A network's volume is the sum of its parts:

| Part | Volume |
|---|---|
| Pipe, end cap, radiator pipe, radiator adaptor | 70 L |
| Valve body, connector port, heat exchanger, each port of a pump, filter, mixer or electrolyzer | 200 L |
| [Scrubber](Scrubber) | 200 L |
| [Vent](Vent), [passive vent](Passive-Vent) | 400 L |
| [Canister](Canister) on a port | 1,000 L |
| [Large gas tank](Large-Gas-Tank) | 10,000 L |

## How it behaves

- **Networks update once a second,** and only in loaded, ticking chunks.
- **Gas reacts in pipes.** There's no spark in a pipe, so a fuel burns there only above its autoignition temperature.
- **Splitting and joining share gas by volume.**
- **Breaking a part** releases its share of the gas, by volume, into its block. The rest of the network keeps the rest.
- **Bursting:** a pipe, cap, radiator pipe or radiator adaptor bursts when its network is more than 100 atm (10,132.5 kPa) above the air around it. One segment is destroyed, with no drop, and the whole network's gas pours into that block. Valves, ports and device bodies never burst. A [canister](Canister) or [large gas tank](Large-Gas-Tank) on the network ruptures first, at 9,120 kPa. A server can change the burst pressure or turn bursting off: `[pipes] burst_kpa` in the [server config](Server-Configuration#pipes).
- **Leaking** (*not in 1.2.0*): off by default. With `[pipes] leak_kpa` set, a network more than that above the air around one of those segments leaks there, one segment at a time, with a hiss and a jet. See [Pipe](Pipe#notes).
- **The wrench won't remove a part** whose network is more than 2 atm (202.65 kPa) above the air around it. See [Wrench](Wrench).

## Reading a network

Use the [atmos analyzer](Atmos-Analyzer) on any pipe to read its network's pressure, temperature and gases. With [Jade](Jade) installed, looking at any block of a network shows the same reading. A [gauge](Gauge) on a pipe shows one reading on a dial, all the time.
