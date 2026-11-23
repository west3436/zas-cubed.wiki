# Thermoelectric generator

*Not in 1.2.0. Arrives with the next release.*

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/teg.png" width="96" height="96" align="right" alt="Thermoelectric Generator">

Makes power from a temperature difference. Hot gas flows past one side of the core and cold gas past the other; the core moves heat from the hot stream to the cold one and turns part of it into FE.

It has three blocks: the **core** and a **circulator** on each side.

## Recipes

<table>
<tr><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/radiator_pipe.png" width="32" height="32" alt=""><br><sub><a href="Radiator-Pipe">Radiator Pipe</a></sub></td><td width="96" height="72" align="center"><sub>Copper Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/teg.png" width="48" height="48" alt=""><br><b>Thermoelectric Generator</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/capacitor.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#capacitor">Capacitor</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/cable_coil.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#cable-coil">Cable Coil</a></sub></td></tr>
</table>

<table>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/micro_manipulator.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#micro-manipulator">Micro-Manipulator</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td rowspan="3" align="center" width="40">→</td><td rowspan="3" align="center" width="110"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circulator.png" width="48" height="48" alt=""><br><b>Circulator</b></td></tr>
<tr><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/machine_frame.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#machine-frame">Machine Frame</a></sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/pipe.png" width="32" height="32" alt=""><br><sub><a href="Pipe">Pipe</a></sub></td></tr>
<tr><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td><td width="96" height="72" align="center"><img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/circuit_board.png" width="32" height="32" alt=""><br><sub><a href="Crafting-Components#circuit-board">Circuit Board</a></sub></td><td width="96" height="72" align="center"><sub>Iron Ingot</sub></td></tr>
</table>

## Setting it up

```
            hot in                cold in
              │                      │
        [circulator] ─ [core] ─ [circulator]
              │                      │
            hot out               cold out
```

1. Place the **core**. Its front, with the lit bars, faces you. Its left and right sides are where the circulators go.
2. Place a **circulator** against each side. Its two pipe ends must point away from the core: up and down, or along the core's front and back. It passes gas from its back end to its front end, like a pump; the arrow on it shows which way. Placed right, a short pipe joins it to the core.
3. Pipe a hot loop through one circulator and a cold loop through the other, each with a [pump](Pressure-Pump) in it. A circulator's two ends must be on different networks, and the pump keeps its inlet side higher. Which side is hot doesn't matter: the core works it out each second.
4. Open the core and switch it on.

Place it **against a controller**, like a [generator](Generator), and the controller takes its power. Other mods' cables can take it too.

## How it works

- A circulator needs no power and no switch. It moves gas from its inlet to its outlet while the inlet is more than **5 kPa** higher, at most **500 L** a second. Gas never flows back through it.
- Each second, the core takes heat from the hot stream as if the two streams touched, turns a share of it into FE, and gives the rest to the cold stream. **No energy is made or lost**: the heat out of the hot stream is the FE plus the heat into the cold stream.
- The share is **half the Carnot efficiency** of the two inlet temperatures: 600 K against 300 K gives 25 %. It never beats what the second law allows for the two streams.
- Switched off, the circulators still pass gas, untouched.
- A full store makes nothing: the heat all goes to the cold stream.

## The window

Its state and switch, a table of the hot and cold streams in and out (temperature and pressure), what it makes in FE/t and its store.

| State | Meaning |
|---|---|
| Running | Making FE |
| No circulators | A side has no circulator serving it |
| No flow | A stream isn't moving |
| No ΔT | Both streams are the same temperature |
| Store full | Nothing takes its FE |

## Numbers

| | |
|---|---|
| Efficiency | Half of Carnot |
| 1 FE | 2.5 J of work, as Mekanism counts it |
| Store | 100,000 FE |
| Circulator | 5 kPa friction, 500 L/s at most |

**Examples:**
- 10 mol/s of nitrogen at 600 K against 10 mol/s at 300 K moves about 31 kJ a second and makes about 7.8 kJ, about 156 FE/t.
- A [volume pump](Volume-Pump)'s full 100 L/s at 1,000 kPa on each side, 1,000 K against 280 K, makes about 1,000 FE/t, as much as twelve of Mekanism's heat generators burning fuel.

A server can change these: see [Server configuration](Server-Configuration#generators).

## Notes

- Its front lights more bars, and gives more light, the more it makes: one bar for any output, then one more at 25, 100, 400 and 1,600 FE/t.
- It hums while it runs. A circulator whirs while gas passes and its fan turns.
- Using a circulator opens its core's window.
- A circulator that serves a core shows a short pipe into the core's side. No pipe: it isn't serving it.
- A computer can read and switch it: see [CC: Tweaked](CC-Tweaked#thermoelectric-generator).
- Breaking the core loses its stored power.

## Redstone

*Not in 1.2.0.* The core's window has a **Redstone** row: ignored, high or low. Held, it makes no FE and its circulators pass their gas unchanged. A comparator reads its store of FE. Circulators have no setting. See [Automation](Automation#redstone-setting).
