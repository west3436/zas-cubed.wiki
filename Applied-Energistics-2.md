# Applied Energistics 2

*Not in 1.1.0. Arrives with the next release.*

With [Applied Energistics 2](https://modrinth.com/mod/ae2) installed, each gas is a type of stack your ME network holds, next to items and fluids. [Gas cells](#gas-cells) hold it in drives, and import, export and storage buses work on [pipes](Pipe), [connector ports](Connector-Port), [large gas tanks](Large-Gas-Tank), and any other mod's block that offers ZAS³ gas.

Nothing is needed but the mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | AE2 19.0.24 and newer, for Minecraft 1.21.1 |
| An older one | No gases in ME, with one warning in the log. AE2 still runs |
| Not installed | Nothing of the adapter loads |
| ZAS³ Atmospherics [switched off](Server-Configuration#zas_atmos-startuptoml) | Gases in ME still work, with other mods' gas blocks |

## Where the gas is kept

Gas is kept in [gas cells](#gas-cells) or **in your tanks**, behind storage buses. AE2's own cells hold items or fluids, not gas.

To keep it in your tanks:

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

## Gas cells

**Gas storage cells** hold gas the way AE2's fluid cells hold fluids. Put one in an ME drive or an ME chest. They sit in AE2's own creative tab.

| Cell | Holds, of one gas | Idle power |
|---|---|---|
| 1k ME Gas Storage Cell | 325,120 mol | 0.5 AE/t |
| 4k ME Gas Storage Cell | 1,300,480 mol | 1 AE/t |
| 16k ME Gas Storage Cell | 5,201,920 mol | 1.5 AE/t |
| 64k ME Gas Storage Cell | 20,807,680 mol | 2 AE/t |
| 256k ME Gas Storage Cell | 83,230,720 mol | 2.5 AE/t |

- A cell holds up to 18 gases. Each gas it holds takes room, as a type does in a fluid cell, so a cell of many gases holds less.
- A byte is 320 mol. A 1k cell holds about what a 1k fluid cell holds in mB, counting 1 mB as 1 L at one atmosphere.
- The light on a cell in a drive shows how full it is, as for AE2's cells.
- In a **cell workbench**, set the gases a cell may take, drag them in from [EMI](JEI-and-EMI), and add an inverter, equal distribution or void card.

### Making them

- **ME Gas Cell Housing:** quartz glass and redstone over three gold ingots. AE2's item housing is iron, its fluid housing copper.
- **A cell:** a housing and one of AE2's storage components, 1k to 256k. Or craft it whole, with the component in the middle of the housing's recipe.
- **A bigger cell:** a cell and a bigger storage component make the bigger cell, with the gas still in it, and give the smaller component back.
- **Take one apart:** use an empty cell while sneaking. You get the housing and the component back. A cell with gas in it stays whole.

### Portable gas cells

A **portable gas cell**, 1k to 256k, is a gas cell with its own terminal: use it to see the gases it holds. A gas has no container to take out by hand, as a fluid has its bucket. Make it from an ME chest, an energy cell, a gas cell housing and a storage component. It holds half what a storage cell of its size holds, 161,280 mol for a 1k, and runs on AE power: charge it in an ME charger. It takes energy cards, and the cards a storage cell takes. Used empty while sneaking, it comes apart.

## Keeping gases apart

ME counts each gas on its own, but a tank holds a mixture. To store gases separately:

- Give each tank its own storage bus. A [gas cell](#gas-cells) is set to its gases in a cell workbench.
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
