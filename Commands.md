# Commands

Every ZAS³ command starts with `/zas`. They inspect and edit the atmosphere, check the simulation, profile it, switch the preset and report on life support. They are for operators and testers.

## Permission

Every `/zas` command needs permission level 2 by default, vanilla's level for game-changing commands. Change it with `[commands] permission_level` in the [server config](Server-Configuration): 0 lets everyone use them, 4 only the server owner and console. Anyone below the level doesn't see `/zas` at all.

## Where commands act

A command acts in the dimension it runs in. Use `execute in` to target another:

```
/execute in minecraft:the_nether run zas zones
```

Positions take the usual coordinates, `~ ~ ~` included. A position left out is your own.

- **Commands that change gas** queue for the next atmos tick. The command says it queued the change, then reports the outcome when that tick is applied, within about a second. Changes are recorded as `command:<player>`, or `command:server` from the console or a command block.
- **Commands that look inside the simulation** run between atmos ticks and report when they finish.
- **No command loads a chunk.**

## Inspecting

| Command | Reports |
|---|---|
| `/zas at [<pos>]` | The atmosphere at a block: zoned, ambient, paused or unresolved, the zone id, pressure, temperature, and each gas's moles and partial pressure. With no position, at your eyes. At a block with several cells, such as a glass pane, it names the cell |
| `/zas at point <x> <y> <z>` | The same at an exact point: the cell holding it, or the nearest cell if the point is inside a block |
| `/zas zone <id>` | A zone's details: cells, volume, breached or enclosed, paused, pressure, temperature, total moles, its openings to other zones and to the open air, who pinned it, and each gas |
| `/zas zone at [<pos>]` | The same for the zone at a block, or at your eyes |
| `/zas zones` | The dimension's zone and cell counts, the atmos tick, and the first 10 zones |

Each half of a glass pane in the wall of a sealed room is its own cell:

```
> /zas at point 3.2 65.5 1.5
Atmosphere at 3.2 65.5 1.5 (3 65 1, sub-cell 0 of 2) in minecraft:overworld: zoned, zone 8
> /zas at point 3.8 65.5 1.5
Atmosphere at 3.8 65.5 1.5 (3 65 1, sub-cell 1 of 2) in minecraft:overworld: ambient, zone -
```

Oxygen added to a sealed 3 × 3 × 3 room:

```
> /zas zone at 2 64 2
Zone 8: 27 cells, 27000 L, enclosed, active
  102.228 kPa, 293.15 K, 1132.42 mol
  Edges: 0 to zones, 0 to the ambient, 0 open faces
  Nitrogen (zas:nitrogen): 886.714 mol, 80.0467 kPa
  Oxygen (zas:oxygen): 245.709 mol, 22.181 kPa
```

## Editing gas

| Command | Does |
|---|---|
| `/zas gas add <pos> <gas> <moles> [<temperature>]` | Adds gas at a point, at the given temperature in K or the point's own. In a sealed space this forms a zone. In the open air the gas is lost |
| `/zas gas remove <pos> <gas> <moles>` | Removes gas at a point. The open air supplies whatever gas it holds |
| `/zas gas set <pos> <gas> <moles>` | Sets the moles of a gas in the zone at a point. The point must be in a zone: use `add` to form one |
| `/zas gas fill <from> <to> <gas> <moles>` | Adds that many moles at every block in the region that holds gas |
| `/zas gas vent <from> <to> [<gas>]` | Removes all gas, or all of one gas, from every zone with a cell in the region |

`fill` and `vent` cover at most 32,768 blocks, as `/fill` does, and need loaded positions. Gas ids complete with Tab.

```
> /zas gas add 0 64 0 zas:oxygen 10
Queued for the next atmos tick, as command:alex
Added 10 mol of Oxygen at 0 64 0, into a zone (by command:alex)
```

## Pinning zones

A pinned zone is never dissolved back into the open air. Devices such as the [area air controller](Area-Air-Controller) pin their rooms. These commands do it by hand.

| Command | Does |
|---|---|
| `/zas pin <pos> [<owner>]` | Pins the zone at a block under an owner id, by default `command:<player>`. In a sealed room with no zone, this forms one holding the open air's gas, adding nothing. In the open nothing is pinned, and the command says so |
| `/zas unpin [<owner>]` | Removes one owner's pins from every zone in the dimension, by default your own |

A zone stays pinned while any owner pins it. `/zas zone` lists them.

```
> /zas pin 2 64 2
Queued a pin for the next atmos tick, as command:alex
Pinned zone 12 at 2 64 2 (by command:alex)
> /zas unpin
Queued the removal of the pins of command:alex for the next atmos tick
Removed the pins of command:alex
```

## Resetting a region

| Command | Does |
|---|---|
| `/zas reset <from> <to>` | Resets every zone with a cell in the region: its cells go back to open air and its gas is removed |

```
> /zas reset 0 64 0 3 66 3
Queued resetting 1 zones for the next atmos tick, as command:alex
Reset 1 zones to the ambient: removed 1132.42 mol (by command:alex)
```

- **A zone goes whole,** even with one cell in the region. A region on a pane between two rooms resets both.
- **The removed gas is recorded against you** by the invariant checker. Its report covers one atmos tick, so run `/zas checker run` just before the reset, or keep the checker on and read `/zas checker report` straight after.
- **A paused zone is skipped,** and the command says how many it skipped. Load its chunks or resume the dimension, then reset it.
- **Pins go with the zone.** A device that needs the room pins it again.
- **Neighbouring zones may start venting** into the reset area.

The region covers at most 32,768 blocks and needs loaded corners. It's refused in a dimension excluded from simulation.

## Pausing a dimension

Stops the simulation in the current dimension without a restart, for example to look into a problem. Other dimensions keep running.

| Command | Does |
|---|---|
| `/zas pause [<reason>]` | Pauses the dimension from the next atmos tick and records who paused it and why. If it's already paused, it says by whom, and the first pause stays |
| `/zas resume` | Ends the pause from the next atmos tick |

While paused, every zone behaves as if its chunks were unloaded:

- **It keeps its gas** and reads as `paused`, with its last-known state. It doesn't exchange, burn, react, conduct heat or dissolve.
- **Gas sent to it is lost; gas taken from it is supplied** at its last-known state without changing it. Devices keep working against that state.
- **Block changes touching it are held** until the dimension resumes, then applied in order.
- **No new zones form.** Open air still reads and acts as open air.

The pause is saved with the world and lasts through restarts. `/zas zones` shows who paused the dimension and why.

**An engine error pauses the dimension the same way.** The server logs the error and keeps running, the pause is by `zas:engine`, and the dimension goes back to its last good atmos tick. Read the log before `/zas resume`: if the cause is still there, it pauses again.

```
> /zas pause fixing a leak
Paused the atmosphere of minecraft:overworld from the next atmos tick (by command:alex: fixing a leak)
> /zas resume
Resumed the atmosphere of minecraft:overworld from the next atmos tick
```

## Checking the simulation

### `/zas audit <from> <to> [repair]`

Checks that the simulation's view of a region matches the blocks there.

| Finding | Meaning |
|---|---|
| Stale geometry | The simulation holds a different shape than the block there now |
| Zoned cell the blocks don't have | A zone holds a cell that is now solid |
| Opening to unzoned air without an ambient edge | A zone is open to the air but doesn't vent |
| Opening between zones without an edge | Two zones are open to each other but don't exchange |
| Sealed zone that isn't enclosed | A sealed zone actually reaches the open air |
| Unzoned cell enclosed with a zone | A zone's enclosure holds cells outside it |
| Zone cell cut off from its zone | A zone holds a cell it can't reach |
| Ambient edge with no opening | A zone vents, but is actually enclosed |

It lists how many of each and the first 10. Unloaded sections, sections with changes still queued and paused zones are skipped and counted under "Not checked". An audit covers at most 512 chunk sections. With `repair`, stale sections are sent to the simulation again on the next atmos tick. Other findings are only reported.

### `/zas checker [on|off|config|report|run]`

The invariant checker compares each gas's moles before and after every atmos tick with what its sources and sinks explain.

| Command | Does |
|---|---|
| `/zas checker` | Says whether it's on, and whether by command or config |
| `/zas checker on` / `off` | Switches it in every dimension until the server stops |
| `/zas checker config` | Goes back to the config's setting, `[atmos] conservation_checker` |
| `/zas checker report` | Prints this dimension's last report. Gas moved by devices shows under `api` |
| `/zas checker run` | Runs it on the next atmos tick and prints the report |

## Profiling

### `/zas profile [reset]`

Reports, for the dimension:

- the server thread's time on atmos work per game tick (average, 99th percentile and largest) over the last minute;
- each phase of the atmos tick on the worker thread, over the last 100 atmos ticks;
- counts of zones, edges, active edges, fires, paused zones and mirrored sections;
- the queues waiting for the next atmos tick.

`reset` clears the dimension's window. To log every dimension's report regularly, set `[profiling] log_interval_seconds` in the [server config](Server-Configuration).

## Debug overlay

| Command | Does |
|---|---|
| `/zas debug` | Lists the layers you have on |
| `/zas debug <zones\|edges\|cells\|hotspots>` | Switches one layer on or off, for you only |
| `/zas debug all` | Switches every layer on |
| `/zas debug off` | Switches the overlay off |

The layers draw within 2 chunks of you and refresh every atmos tick:

- **`zones`:** each zone's cells, tinted by zone, with pressure and temperature. Paused zones are grey and unresolved regions magenta.
- **`edges`:** each opening out of a zone, coloured by kind (zone to zone cyan or blue, zone to open air red or orange), with its pressure difference.
- **`cells`:** the gas-tight faces (red) and cells of the block under your crosshair.
- **`hotspots`:** each fire, as an orange box labelled with its zone's temperature.

Labels use your [display units](Client-Configuration).

## Datapacks

`/zas datapacks` lists the problems found at the last datapack load: each skipped entry, with its file and the field at fault. See [Datapacks](Datapacks#invalid-files).

## Preset

The [preset](Presets), Normal or Hardcore, sets the defaults of a few options in every mod built on SS13 Framework. Any option can be overridden on its own. `/zas preset` is the framework's `/ss13 preset`, offered under `/zas` too. It needs `/zas`'s [permission level](Server-Configuration#commands-and-profiling). Under `/zas`, an option's name on its own is ZAS³'s.

| Command | Does |
|---|---|
| `/zas preset` | Shows the preset, the preset file it came from, and every mod's options, each marked `[preset]` or `[override]`, with its Normal and Hardcore defaults |
| `/zas preset normal` / `hardcore` | Switches every mod to the preset. Overrides keep their values |
| `/zas preset override <option> <value>` | Overrides one option under either preset. Names and values complete with Tab |
| `/zas preset clear <option>` | Removes an override, so the option follows the preset again |

Changes are saved to `ss13_framework-presets.toml` at once, and apply the next time the option is read. In a singleplayer world without its own preset file, the first change writes a copy into the world, so other worlds keep their values. Other operators are told of each change.

```
> /zas preset override ambient_variant HARDCORE
Overrode zas:ambient_variant with HARDCORE under either preset
  zas:ambient_variant = HARDCORE [override] (Normal NORMAL, Hardcore HARDCORE)
  Preset file: saves/New World/serverconfig/ss13_framework-presets.toml
```

## Life support

These only read. They show what breathing and the hazards make of an entity, so you can follow a check without waiting for death messages.

| Command | Reports |
|---|---|
| `/zas life [<targets>]` | For each living target, or yourself: whether it can breathe, why, and what it breathes from; the hazards that harm it and what protects it; the pressure and temperature at its eyes, the pressure its protection lets through, and the damage per second of each hazard; its health and air. In another mod's breathable area, such as an Ad Astra oxygen distributor's, the pressure, temperature and damage are that area's, and the line says `local` |
| `/zas hazards` | The comfort band and each hazard's switch and scale in your dimension, marking those a dimension override sets |

A zombie in a pumped-down room:

```
> /zas life @e[type=zombie,limit=1,sort=nearest]
Zombie in minecraft:overworld: does not breathe, breathing from none
  Hazards: low pressure; protection: -
  Exposure: 0 kPa (effective 0 kPa), 293.15 K (zoned)
  Damage per second: decompression 1
  Health 18 / 20, air 300 / 300
```

Damage is dealt at each entity's check, every 2 s by default, for the time since the last one.
