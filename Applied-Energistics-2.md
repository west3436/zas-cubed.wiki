# Applied Energistics 2

*Not in 1.1.0. Arrives with the next release.*

With [Applied Energistics 2](https://modrinth.com/mod/ae2) installed, each gas is a type of stack your ME network holds, next to items and fluids. Import, export and storage buses work on [pipes](Pipe), [connector ports](Connector-Port), [large gas tanks](Large-Gas-Tank), and any other mod's block that offers ZAS³ gas.

Nothing is needed but the mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | AE2 19.0.24 and newer, for Minecraft 1.21.1 |
| An older one | No gases in ME, with one warning in the log. AE2 still runs |
| Not installed | Nothing of the adapter loads |
| ZAS³ Atmospherics [switched off](Server-Configuration#zas_atmos-startuptoml) | Gases in ME still work, with other mods' gas blocks |

## Where the gas is kept

AE2's storage cells hold items or fluids, so none holds gas. **Gas is kept in your tanks**, behind storage buses:

1. Put a [large gas tank](Large-Gas-Tank) down, or a pipe network with [canisters](Canister) on [connector ports](Connector-Port).
2. Put a **storage bus** against a part of it, on a cable of your network.
3. The terminal lists each gas in it, in moles.

A bus can touch:

| Block | Where |
|---|---|
| Large gas tank | Under its lower half |
| Connector port | Under it, with nothing else there |
| Pipe | The side of a pipe joined on two faces or more. A pipe end leaks |
| Another mod's block | Wherever it offers ZAS³ gas |

A gas bus leaves alone a tank that holds gas as a fluid or as a [Mekanism](Mekanism) chemical. AE2 reaches those as what they are: a fluid tank with its own fluid buses, a Mekanism tank with Applied Mekanistics. Through both, the same gas would be counted twice.

The other way round too: where a mod such as NuclearCraft stores a gas as a fluid, ZAS³'s gas blocks also show their gas as that fluid to other mods' pipes, but never to AE2. A storage bus on a tank of nitrogen lists the nitrogen once, as gas.

A canister has no face for a bus. Stand it on a connector port and put the bus under the port.

## Keeping gases apart

ME counts each gas on its own, but a tank holds a mixture. To store gases separately:

- Give each tank its own storage bus.
- Set each bus's filter to one gas: use the bus's **partition** button while its tank holds only that gas, or drag the gas in from [EMI](JEI-and-EMI).

An import bus on a tank of air then sends the oxygen to one tank and the nitrogen to the other.

## Buses

| Bus | What it does |
|---|---|
| Import | Takes each gas out of the block into ME. With a filter, only those gases |
| Export | Puts the gas in its filter into the block. Set the filter by dragging the gas from EMI: without EMI, an export bus can't be set to a gas |
| Storage | Makes the block's gas part of ME storage |

A bus moves 5 mol for each operation, about what it moves of a fluid. Acceleration cards work as usual.

**Gas leaving ME is at 293.15 K**, whatever temperature it went in at. It mixes with what the block holds. A server can change this temperature: see [Settings](#settings).

## Amounts

- ME counts gas in whole millimoles and shows moles: 1,000 is 1 mol. It counts by the mole, not in mB, so the server's [`[units]`](Server-Configuration#units) factor doesn't change it.
- Less than a millimole of a gas isn't taken. It stays in the block.
- No gas is made or lost when ME rounds. If a block takes part of a millimole less than it said, that part goes into the air there.
- An ME interface or pattern provider slot holds up to 160 mol of one gas. Break it, and the gas in it goes into the air.

## In the terminal

Each gas shows with the icon [JEI and EMI](JEI-and-EMI) use, in the gas's colour. Hover for its name and formula.

## Settings

In `zas-ae2-server.toml`. It is there only with AE2 installed. See [Server configuration](Server-Configuration).

| Key | Default | Meaning |
|---|---|---|
| `[gas] leaving_temperature` | `293.15` | The temperature, in K, of gas leaving ME storage. 3 to 10,000 |

## For mod developers

Your block works with these buses if it provides `IGasHandler` on the face a bus touches. See the [API guide](API-Guide).
