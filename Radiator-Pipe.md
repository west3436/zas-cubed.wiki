# Radiator pipe

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/radiator_pipe.png" width="96" height="96" align="right" alt="Radiator Pipe">

A finned pipe. It trades heat between the gas inside and the air around it, or radiates heat away into a vacuum. Use it to cool or warm a gas line.

## Recipe

<table>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Iron Bars</sub></td><td rowspan="1" align="center" width="40">→</td><td rowspan="1" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/radiator_pipe.png" width="48" height="48" alt=""><br><b>Radiator Pipe</b></td></tr>
</table>

*Shapeless: any arrangement.*

## Placing

- It joins only radiator pipe and the radiator end of a [radiator adaptor](Radiator-Adaptor). It never joins normal pipe or devices directly.
- Its ends are closed, so it never leaks, even alone.
- No power, no facing, no dye.

## Numbers

| | |
|---|---|
| Volume | 70 L per block |
| Heat to the air around it | 20 W per K of difference, per block |
| In a vacuum | Radiates at emissivity 0.9 over 1 m² per block |
| Bursts | Above 100 atm over the air around it |

- Each block moves no more heat in a second than it takes to bring its gas and its block's air level.
- In open air with no vacuum, and in airless rooms or paused zones, it does nothing.
- Servers can change both rates under `[radiators]` in [`zas_atmos-server.toml`](Server-Configuration).

To move heat between two networks without mixing them, use a pair of [heat exchangers](Heat-Exchanger).
