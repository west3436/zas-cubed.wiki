# Sable

With [Sable](https://modrinth.com/mod/sable) installed, rooms on its moving structures (sub-levels: the ships of [Create Aeronautics](Create-Aeronautics), and anything built with `/sable assemble`) work as rooms anywhere do. They [keep their air](#rooms-keep-their-air) as the structure is built, moves, unloads and comes back; you [breathe the cabin](#on-board) you stand in; and a hole in the hull lets in the dimension's open air.

Nothing is needed but the mods: the adapter is inside the ZAS³ jar and turns itself on. It works with Sable alone, and with any mod built on it.

| | |
|---|---|
| Supported | Sable 2.0.0 and newer, for Minecraft 1.21.1 |
| Older Sable | The adapter stays off, with one warning in the log. All the mods still run |
| No Sable | Nothing of the adapter loads |

## Rooms keep their air

A room on a structure keeps its gas and its temperature when:

- **the structure is built:** the room's blocks become a sub-level, and the room goes with them;
- **it splits:** the room goes with the part it is in;
- **it is taken apart:** the room goes back into the world with its blocks, turned as they are. ZAS³'s vents, pumps, filters and other parts face the way the structure turned them, still on their pipes;
- **it unloads** as it flies where no player is, and loads again when one comes near;
- **the server restarts.**

Nothing breaches or vents on the way. A room goes only if the blocks that move close it in. The air of a hangar the ship leaves stays in the hangar, and a room the ship only stands beside, or reaches around, stays where it is.

A structure that is destroyed, or falls out of the world, takes its air with it.

## On board

- **You breathe the cabin you stand in,** as the world shows it, wherever the structure flies and however it turns. The [HUD](HUD-and-Sounds) and the [hazards](Breathing-and-Hazards) read it, and so do your [internals](Suits-and-Internals), [fire](Fire) and the [multitool](Multitool).
- **A hole in the hull** opens the cabin to the open air of the dimension the structure is in, as a hole in any room does. It hisses and puffs at the hole where the structure is, the puffs going out the way it faces, and the rushing air pushes you and mobs on board towards the hole. Carried towards a hole one block high, you crawl through it, as on the ground.
- **Working devices on board,** such as pumps, vents and scrubbers, are heard where the structure is, and the sound follows it. Vents and scrubbers puff from their grilles there, the way the structure faces.
- **A [gas fire](Fire) on board** is heard in the cabin where the structure is, and the sound follows it as it flies and turns. A [Fire Alarm](Fire-Alarm) on board sounds there too.
- **Coordinates** that the [Atmos Analyzer](Atmos-Analyzer) and the [controller](Area-Air-Controller) windows show are where the world shows the block. `/zas at` still takes the coordinates where Sable keeps the blocks.
- **Off the structure,** you breathe the air where you are.
