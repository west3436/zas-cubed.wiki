# Gas miner

<img src="https://raw.githubusercontent.com/wiki/west3436/zas-cubed/images/items/gas_miner.png" width="96" height="96" align="right" alt="Gas Miner">

A creative block that makes gas from nothing. Its face puts one gas into the room in front of it until the room reaches a target pressure. Use it to fill test rooms, or to stand in for a planet's supply.

## Finding one

Creative mode only. It has no recipe, survival can't break it, it drops nothing, and explosions don't harm it. The creative tab has it.

## Placing it

It faces you as you place it, in any of six directions. Its gas goes into the block in front of its face. A band round its sides shows its gas's colour.

## The window

Use it to open its window. Anyone can read it, but only operators and players in creative can change it, unless the server lets everyone.

| | |
|---|---|
| State | Off, Filling, At target, Open air or Settling. On / Off switch |
| Room | The pressure in front of it |
| Target | −100, −10, +10, +100 kPa; 0 to 10,000 kPa; Default button (101.325 kPa) |
| Temp | −100, −10, +10, +100 K; 3 to 2,000 K; Default button (293.15 K) |
| Gas | One box per gas the server defines. Tick one to make it |

## How it fills

- It adds up to 1,000 mol a second, less as the room nears its target, and stops at the target. Within 0.1 % below the target counts as there, so a room whose hot or cold gas settles a little doesn't keep it topping up.
- A new gas goes in on top of what is there. It never takes gas out.
- Its gas comes in at its own temperature, so a hot setting warms the room as it fills.
- A sealed room without a zone yet gets one from its first gas.
- **In the open air,** its gas is lost. It then waits 10 seconds before it tries again, and reads Open air.
- It needs no power.

## Settings

In `zas_atmos-server.toml`, `[gas_miner]`:

| Key | Default | Meaning |
|---|---|---|
| `rate` | `1000` | The most gas it adds a second, in mol, 1 to 100,000 |
| `max_target` | `10000.0` | The highest target, in kPa, 1 to 30,000 |
| `open_air_wait` | `10` | How long it waits after its gas went to the open air, in seconds, 1 to 600 |
| `anyone_can_change` | `false` | Whether every player can change a miner from its window. Off, only operators and players in creative can |

## Redstone

Its window has a **Redstone** row. Held, it adds nothing and its lamp goes out; its window still shows the room. A comparator reads the room's pressure against its target: 15 at the target, 0 while off. See [Automation](Automation#redstone-setting).

## Computers

With [CC: Tweaked](CC-Tweaked#gas-miner), it is a `zas_gas_miner` peripheral.
