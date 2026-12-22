# PneumaticCraft

With [PneumaticCraft: Repressurized](https://modrinth.com/mod/pneumaticcraft-repressurized) installed:

- Pneumatic Armor [is a suit](#pneumatic-armor), and its air [feeds your internals](#its-air-for-internals).
- Machines and tubes that leak [fill the room](#leaks) with air.
- Its heat blocks [warm and cool rooms](#heat).

Nothing is needed but both mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | PneumaticCraft: Repressurized 8.0.3 and newer, for Minecraft 1.21.1 |
| Older PneumaticCraft | The adapter stays off, with one warning in the log. Both mods still run |
| No PneumaticCraft | Nothing of the adapter loads |

## Amounts

PneumaticCraft counts air as volume times pressure: mL times bar above the outside. ZAS³ counts gas in moles.

**1 mL of PneumaticCraft's air is 1 mL of standard air at 1 bar and 20 °C**, about 0.000041 mol. One block of room at one atmosphere is about a million.

Its air is [standard air](Gases): 79 % nitrogen, 21 % oxygen, at 20 °C.

The factor is a [server setting](#settings).

## Pneumatic Armor

The four pieces are rated as the [softsuit](Softsuit) is:

| Pressure | Temperature | Breathing |
|---|---|---|
| Vacuum to 1 atm. **Not** high pressure | 0 to 500 K | The helmet seals |

- Each piece covers its [share](Suits-and-Internals#how-protection-adds-up): all four for full protection.
- Charged or not, with or without upgrades.
- The helmet seals your breathing. Air comes from a tank: the armour's own, or a [gas tank](Gas-Tanks).

### Its air for internals

Each piece is a tank for [internals](Suits-and-Internals#internals) while it holds at least 1 bar.

- **Switch internals on** with the ZAS³ internals key.
- **It delivers at 101.3 kPa,** as a gas tank does.
- **Which piece:** internals look in their [usual order](Suits-and-Internals#which-tank): chestplate, helmet, leggings, boots. A piece under 1 bar is passed over, so when the chestplate runs low the helmet takes over. When every piece is under 1 bar and you carry no other tank, internals switch off.
- **The air is taken out of the piece.** Its pressure falls as PneumaticCraft shows it, and its upgrades have less to run on.
- **How long:** from 10 bar, the chestplate lasts about an hour, each other piece about half an hour. The whole set lasts about two and a half hours, less what the upgrades use.
- A piece in your hotbar or offhand counts too, as a gas tank there would.

### Changing it with a datapack

The rating is [protection data](Datapack-Life-Support#protection) in the built-in datapack: `data/pneumaticcraft/zas/protection/pneumatic_helmet.json` and `pneumatic_armor.json`. The air supply is code.

## Leaks

A PneumaticCraft machine or tube with an open side leaks from it. If a room's air is in front of that side, the room gains the air.

- **What leaks:** whatever PneumaticCraft leaks, such as a tube with an open end or an Air Compressor with nothing on its front, however slowly. Air vented by a Security Upgrade or a Safety Tube Module counts too.
- **How much:** as in PneumaticCraft, 40 mL a tick for each bar, and 20 mL more. A tube at 5 bar leaks 220 mL a tick, about 0.18 mol a second.
- **Where:** into the room in front of the open side. In the open air, a vacuum zone or a full block, the air goes where it does without ZAS³: nowhere.
- **Nothing is made or lost:** the room gains exactly what the machine loses.

**What isn't counted:** a machine below the outside pressure. It draws air in, as PneumaticCraft has it, and the room loses none.

A [server setting](#settings) turns the leaks off. PneumaticCraft then deletes the air, as it does without ZAS³.

## Heat

PneumaticCraft's heat blocks exchange heat with the room they stand in. A hot Compressed Iron Block warms a sealed room. A Vortex Tube's cold end cools it.

- **Which blocks:** every block that has PneumaticCraft's heat: Compressed Iron Blocks, Heat Sinks, Vortex Tubes, Heat Pipes and the machines that run on heat. Another mod's block with PneumaticCraft's heat counts too.
- **Which sides:** each side PneumaticCraft counts as joined to what's beside it, where that is a room's air. A side against a full block exchanges nothing.
- **How fast:** each such face conducts 10 W/K, less through the block's own resistance as PneumaticCraft counts it. A Compressed Iron Block's face passes about 9.95 W/K.
- **Nothing is made or lost:** the room gains exactly what the block loses, and neither passes the other's temperature.
- **Not in the open air, in a near vacuum or in a paused zone.**

**1 unit of PneumaticCraft's heat is 100 J,** as PneumaticCraft's own Mekanism integration counts it. A Compressed Iron Block holds 1,000 J/K. At 1,000 K on the floor of a small sealed room it gives the room about 35 kW at first, through five faces. The most one block passes is 50 kW, all its faces together. Both are [settings](#settings).

PneumaticCraft still loses heat to the air beside a block as it does without ZAS³. That heat isn't added to the room.

Mekanism's heat blocks that PneumaticCraft joins to its own are left to the [Mekanism adapter](Mekanism#heat), so their heat counts once.

## Settings

`zas-pneumaticcraft-server.toml`, a [server config](Server-Configuration): `config/`, or `<world>/serverconfig/` for one world. The file exists only with PneumaticCraft installed. Changes need no restart.

| Key | Default | Meaning |
|---|---|---|
| `[air] moles_per_millilitre` | `4.1028e-5` | Moles of standard air in 1 mL of PneumaticCraft's air, 0 to 0.041 |
| `[air] leaks_fill_rooms` | `true` | Add what leaks into a room to the room. `false`: PneumaticCraft deletes it, as without ZAS³ |
| `[heat] joules_per_heat_unit` | `100.0` | How many joules one unit of PneumaticCraft's heat is, 0.001 to 10,000,000 |
| `[heat] face_conductance` | `10.0` | What one face of a heat block conducts to a zone's gas, in W/K, 0 to 10,000. `0` turns the exchange off |
| `[heat] max_watts` | `50000.0` | The most one heat block passes to and from its rooms, in W, 0 to 10¹². `0` is no limit |
