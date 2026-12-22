# Datapack: geometry and heat

## Geometry overrides

ZAS³ works out a block's gas shape, which faces seal and how much gas it holds, from its collision shape. An override replaces that for chosen blocks:

```
data/<namespace>/zas/geometry_overrides/<path>.json
```

```json
{
  "blocks": ["minecraft:sponge", "#mymod:gratings"],
  "sealed_faces": ["down", "up"],
  "volume": 600
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `blocks` | list | yes | Block ids, or block tags with a leading `#`. Unknown ids and tags are skipped, so a pack can name blocks of mods that aren't installed |
| `sealed_faces` | list | no | The gas-tight faces: `down`, `up`, `north`, `south`, `west`, `east`. The rest are open. Default none |
| `volume` | number | yes | Gas volume in L, 0 to 1,000. A block of 0 L holds no gas and seals every face, whatever `sealed_faces` says |
| `fluid_seals` | boolean | no | Whether a state of these blocks holding a fluid stays gas-tight, so the override applies to dry states only. Default `false`: the override applies to every state |

- An overridden block is a single cell.
- When several overrides match, one naming the block beats one matching it by tag. Between equals, the file whose id sorts last wins.
- **Fluids:** a position holding a fluid, flowing, still or waterlogged, holds no gas and seals every face. An override without `fluid_seals` has the last word, so a pack file naming `minecraft:oak_fence` makes a wet oak fence pass gas unless it also says `fluid_seals`.

**Shipped,** in `data/zas/zas/geometry_overrides/`, for blocks whose collision shape misleads. Replace one with a file at the same path:

| File | Blocks | Geometry |
|---|---|---|
| `leaves.json` | `#minecraft:leaves` | Open, 1,000 L, unless waterlogged |
| `scaffolding.json` | scaffolding | Open, 1,000 L, unless waterlogged |
| `fences.json` | `#minecraft:fences`, `#minecraft:fence_gates`, iron bars | Open, 1,000 L, unless waterlogged |
| `honey_block.json` | honey block | Gas-tight, 0 L |

## Zone boundaries

Blocks in the block tag `#zas:zone_boundary` pass gas but keep the zones on either side apart, as doors do. It holds `#minecraft:doors` and `#minecraft:trapdoors`, and the device mod adds its firelock, airlocks and door with firelock.

- **Which faces:** a block that opens and closes keeps zones apart across the faces it seals in one state but not the other: a door across the face its panel closes against and the face it swings to. Its own cells join the space on its other sides, so a door belongs to the room it faces. Opening and closing it never splits or rebuilds a zone.
- **One volume:** a tagged block with an `open` property holds the gas volume of its open state in every state, so opening it never changes a zone's volume.
- **Other blocks:** a tagged block that doesn't open keeps zones apart across every face.

## Heat data

How well blocks conduct heat, and whether they are heat sources:

```
data/<namespace>/zas/thermal/<path>.json
```

```json
{
  "blocks": ["#minecraft:wool", "#minecraft:wool_carpets"],
  "transmittance": 0.04
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `blocks` | list | yes | Block ids, or block tags with a leading `#` |
| `transmittance` | number | no | U in W/(m²·K) per block-thick layer, 0 to 1,000,000. Layers add like resistors: 1/U = Σ 1/Uᵢ. 0 lets no heat through at all, by conduction or radiation |
| `temperature` | number | no | Makes the blocks heat sources at this temperature in K, 0 to 1,000,000. A source ends any heat path that reaches it |

A file needs `transmittance`, `temperature` or both. Each field is resolved on its own: a file naming the block beats a tag's, then the file whose id sorts last wins. A block with no `transmittance` uses `[heat] fallback_transmittance` from the [server config](Server-Configuration), 1.7, as stone.

**Shipped transmittance:**

| File | Blocks | U |
|---|---|---|
| `wool.json` | wool, carpets | 0.04 |
| `wood.json` | planks, logs, wooden slabs, stairs, doors, trapdoors, fences, fence gates | 0.15 |
| `stone.json` | Overworld and Nether base stone, stone bricks, stones, cobblestones, smooth stone | 1.7 |
| `ice.json` | `#minecraft:ice` | 2.2 |
| `glass.json` | glass blocks and panes | 5.8 |
| `metal.json` | iron, gold, copper and netherite blocks, iron bars, iron door, iron trapdoor | 50 |
| `station_blocks.json` (device mod) | [station wall, reinforced station wall, reinforced glass](Station-Walls-and-Glass) | 0 |

**Shipped heat sources,** in `data/zas/zas/thermal/sources/`:

| Block | Temperature |
|---|---|
| lava | 1,450 K |
| magma block | 1,000 K |
| ice | 273 K |
| packed ice | 263 K |
| blue ice | 253 K |
| snow block | 268 K |

Lava, magma and snow conduct at the fallback 1.7, and the ices at 2.2. Lava seals, so it warms a room it touches through its own layer.
