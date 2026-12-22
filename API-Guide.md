# API guide

ZAS³'s API (mod id `zas`) lets other mods read the atmosphere, move gas and heat, supply a dimension's air, add hazards, protect wearers and react to zone events. It is a library jar that your mod nests (jar-in-jar), so your mod can call it whether or not ZAS³ is installed. Without ZAS³ every call has a safe answer, given in each section below.

- **Source:** [`zas-api`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api) on GitHub. Every public type has javadoc. See [Javadoc](API-Javadoc).
- **Example:** [`example-addon`](https://github.com/west3436/zas-cubed/tree/main/example-addon) is a small mod built on the API alone, with a working example of each extension point.
- **Pack makers** get the same calls in scripts: see [KubeJS](KubeJS).
- **Units:** pressures in kPa, temperatures in K, amounts in mol, volumes in L.

## Getting the API

The API is on Maven Central as `io.github.west3436:zas-api`, with sources and javadoc jars. Its jars are also attached to each [GitHub release](https://github.com/west3436/zas-cubed/releases).

> **Snapshots**, built from `main`, are on the Central Portal's snapshots repository. They change without notice, and Sonatype deletes them after 90 days.

With ModDevGradle:

```groovy
repositories {
    // Only needed for snapshots. Releases come from mavenCentral().
    maven {
        name = 'Central Portal snapshots'
        url = 'https://central.sonatype.com/repository/maven-snapshots/'
        mavenContent { snapshotsOnly() }
        content { includeGroup 'io.github.west3436' }
    }
}

dependencies {
    implementation 'io.github.west3436:zas-api:1.3.0'

    // Nest the API with the range [your version, next major).
    jarJar('io.github.west3436:zas-api') {
        version {
            strictly '[1.3.0,2.0)'
            prefer '1.3.0'
        }
    }
}
```

- **Don't list the API in `neoForge { mods { } }`.** It loads as its own module. Listing it splits its package across two modules and the loader crashes.
- **NeoForge keeps the newest nested copy** that satisfies every mod's range, so you may nest a newer minor version than ZAS³ does. Methods added in later versions have defaults, so an older ZAS³ still answers them.

## Threads

Each type says which threads it may be called from. In short:

- **Queries** (`Atmospheres`, `Fires.isBurning`, `GasProperties`, `GasTags`) work from any thread. They read the last applied atmos tick's snapshot, which never changes afterwards.
- **Changes** (`GasMutations`, `HeatMutations`, `ZonePins`, `Fires.ignite`, `BlockGeometry.markDirty`) are server thread only, and throw `IllegalStateException` elsewhere. Their futures complete on the server thread once the atmos tick that applies them is applied, at most one atmos tick later.
- **Callbacks** ZAS³ makes into your code (providers, handlers, events, capabilities) run on the server thread. Keep them cheap.

## Reading the atmosphere

```java
AtmosphereSample here = Atmospheres.at(level, pos);      // a block's largest cell
AtmosphereSample eyes = Atmospheres.of(player);          // at the entity's eyes
double kpa = here.pressure();
double kelvin = here.temperature();
Map<ResourceLocation, Double> partial = here.partialPressures();
Optional<ZoneInfo> zone = Atmospheres.zoneAt(level, pos);
```

- **The state** is `ZONED`, `AMBIENT` (open air), `PAUSED` (a zone that isn't simulated just now, with its last-known state) or `UNRESOLVED` (an unloaded chunk).
- **Points:** a block can hold several cells, as a glass pane holds two. A query at an exact point (`Vec3`) uses the cell containing it, or the nearest cell if the point is inside the block. A query at a `BlockPos` uses that block's largest cell.
- **Without ZAS³** every point is open air at standard pressure and no zone exists.
- **Which gases exist:** `GasProperties.isDefined(gas)` says whether the running server defines a gas id. Check it before handing a gas from another mod's data to a zone. `GasProperties.defined()` lists every gas the server defines. `translationKey(gas)` and `name(gas)` give a gas's name.

## Adding and removing gas

```java
GasParcel gas = new GasParcel(Map.of(StandardAir.OXYGEN, 10.0), 293.15);
GasMutations.add(serverLevel, Vec3.atCenterOf(pos), gas, SourceId.of("mymod", "oxygen_tank"))
        .thenAccept(result -> {
            // result.outcome(): ZONE, AMBIENT (lost to open air), PAUSED (voided) or ABSENT
        });
```

- **Gas added leaves you at the call.** Subtract it from your own store straight away.
- **Gas removed arrives when the future completes,** in `result.moved()`. Less may come than you asked for. Open air supplies its own gases without running out.
- `HeatMutations.add` and `remove` move joules the same way.
- **In a sealed room with no zone,** adding gas forms one.
- **Without ZAS³** every change completes at once with `ABSENT`, and nothing moves.

## Can this entity breathe here?

`Breathing.of(entity)` gives the verdict. Route breathing checks through it, such as a space mod's "has oxygen" check.

```java
Breathability breath = Breathing.of(player);
if (!breath.canBreathe()) {
    // breath.reason() says why: DROWNING, LOW_OXYGEN, ...
}
if (!breath.isProtected()) {
    // breath.hazards() lists what harms it here: COLD, LOW_PRESSURE, ...
}
```

- **Threads:** the main thread of the entity's side. On the client, use the answer for display only.
- **Without ZAS³** it is vanilla's verdict: in air the entity breathes, and with its eyes in water it drowns unless vanilla lets it breathe there.
- **The limits behind it:** `Breathing.oxygenMinimum()` is the least O₂, in kPa, and `ComfortBand.current()` (API 1.4.0) the temperatures that harm no one, in K, as the server has set them.
- **With ZAS³** it follows ZAS³'s breathing, hazard and protection rules. While a player breathes from a tank, the breath is the tank's gas, with source `INTERNALS`.

## Suits and life support

An item that protects its wearer provides `ILifeSupport` for `ILifeSupport.ITEM`. An entity with its own protection, such as a robot, provides it for `ILifeSupport.ENTITY`. Override only what it gives; every part defaults to nothing.

```java
@SubscribeEvent // on the mod bus
static void capabilities(RegisterCapabilitiesEvent event) {
    ILifeSupport suit = new ILifeSupport() {
        @Override public double minPressure() { return 0; }         // down to vacuum, kPa
        @Override public double maxTemperature() { return 500; }    // K
        @Override public boolean sealedBreathing() { return true; } // internals work
    };
    event.registerItem(ILifeSupport.ITEM, (stack, ctx) -> suit, MyItems.PRESSURE_HELMET.get());
}
```

- **Parts:** the pressure range (`minPressure`, `maxPressure`), the temperature range (`minTemperature`, `maxTemperature`), `sealedBreathing` and `gasFiltering` (head slot only), `airflowResistance` (0 to 1) and `internalSupply`.
- **Tanks:** an item holding breathable gas returns an `IInternalSupply` from `internalSupply()`: its `contents()`, its `distributionPressure()` and `draw(moles)`, which must change what `contents()` answers next. Internals look in the armor slots (chest first), extra equipment slots, the offhand, the hotbar and the entity itself, and breathe from the first that holds at least its distribution pressure.
- **Gear with its own switch:** a supply that returns `true` from `alwaysOn()` delivers without the wearer's internals key. Give the supply only while the gear runs. If the wearer's key is on and the first supply found delivers, that one is used; otherwise the first always-on supply that delivers is.
- **A tank without life support:** an item that only holds breathing gas, and gets its protection from [data](Datapack-Life-Support#protection) or has none, provides `IInternalSupply` for `IInternalSupply.ITEM`. Internals look for it in the same places. If the item also has an `ILifeSupport` with a supply, that supply is used.
- **Equipment slots of your own:** a mod that adds slots, as Curios and Accessories do, registers an `ExtraSlotProvider` with `ExtraSlots.register(id, provider)` during mod loading, such as in common setup. Asked for an entity, it gives the visitor each item worn in its slots, with `ExtraSlotKind.HEAD` for a slot on the head and `OTHER` for any other; give the stack in the slot, not a copy, give each once, and leave cosmetic slots out. Internals then look in those slots after the armor slots and before the offhand, and a head slot's item counts as the head piece for `sealedBreathing` and `gasFiltering`. Nothing in an extra slot covers the body or resists airflow. `ExtraSlots.forEach(entity, visitor)` gives what every provider gives, in order of provider id. Since API 1.1.0.
- **Coverage:** each slot covers a share of the body (by default head 0.3, chest 0.4, legs 0.2, feet 0.1). An entity's own life support covers all of it. See [Suits and internals](Suits-and-Internals#how-protection-adds-up).
- **Items you can't change** can get the same parts from [protection data](Datapack-Life-Support#protection).
- **Without ZAS³** the capabilities exist but nothing reads them, and a registered slot provider is never asked.

## Adjusting or cancelling a hazard

`HazardTickEvent` fires just before a hazard harms an entity, on the server thread.

```java
NeoForge.EVENT_BUS.addListener((HazardTickEvent e) -> {
    if (e.hazard() == Hazard.COLD && hasMyThermalPerk(e.entity())) {
        e.setDamage(e.damage() * 0.5);
    }
    if (e.hazard() == Hazard.HYPOXIA && hasMyLungs(e.entity())) {
        e.setCanceled(true);
    }
});
```

- **When:** at each breath check for `TOXIC_GAS`, `LOW_PRESSURE`, `HIGH_PRESSURE`, `COLD` and `HEAT`; once a second on an empty air meter for `HYPOXIA`; at each blow for `AIRFLOW_IMPACT`.
- **The damage** is in HP for the time since the last check, after protection and the hazard's scale.
- **Cancelling** deals no damage and, for `TOXIC_GAS`, applies no effects. Exposure keeps counting. To keep a gas's effects but drop its damage, set the damage to 0.
- **Without ZAS³** it never fires.

## A hazard of your own

A `HazardHandler` runs your code when a gas reaches an entity, such as radiation from a gas you define. Register one for a gas or a gas tag:

```java
HazardHandlers.register(
        ResourceLocation.fromNamespaceAndPath("mymod", "radiation"),
        MY_RADIOACTIVE_GAS,
        exposure -> {
            double dose = exposure.surroundingPressure() * exposure.seconds();
            if (dose > 0.1) {
                exposure.entity().hurt(radiationDamage(exposure.entity()), (float) dose);
            }
        });
```

- **When:** at each breath check of a living entity, once for each of its gases in the breath or at the eyes.
- **`surroundingPressure()`** is what's around the entity and **`breathedPressure()`** what it breathes, in kPa. They differ behind a filter or on a tank.
- **Scale by `seconds()`,** so the check interval changes smoothness, not speed.
- **Deal damage of a type of your own,** and put it in `#minecraft:bypasses_cooldown`. Vanilla drops a hit within half a second of one as large, so with a short check interval much of the damage would be lost. The example addon's [`ExampleHazards`](https://github.com/west3436/zas-cubed/blob/main/example-addon/src/main/java/io/github/west3436/zas/example/ExampleHazards.java) does this.
- **What it does is yours.** `[hazards]` settings and `HazardTickEvent` don't reach it.
- **Not called** for creative and spectator players, or a dead entity.

## Blocks that store gas

A block that stores gas provides `IGasHandler`, so pipes can fill and drain it. The context is the face asked about, or null. The analyzer reads a block that provides it: the handler on the face used, or else the one for no face. Answer for no face if every side should read the block; that handler can refuse every fill and drain.

```java
event.registerBlockEntity(IGasHandler.BLOCK, MyBlocks.TANK_ENTITY.get(), (tank, side) -> tank);
```

- **Methods:** `contents()` (moles, temperature, volume), `fill(gas, action)` (returns what it took) and `drain(moles, action)` (returns what it gave). `Action.SIMULATE` changes nothing.
- **Pipes connect to it.** A [pipe](Pipe) grows an arm toward it, and a device connects on the faces it would join a pipe on. A canister connects only to a connector port. The handler doesn't join the network.
- **Transfers:** each atmos tick the pipe moves each gas toward equal concentration on both sides, as far as your handler allows. ZAS³ asks for `contents()` every atmos tick, so keep it cheap.
- **Conservation:** gas is conserved as long as your return values are true.
- **If it comes or goes,** call `level.invalidateCapabilities(pos)`.
- **If it's broken,** hand its gas to the room with `GasMutations.add`, unless `Relocations.isMoving(level, pos)`: then a [mover](#moving-blocks-with-their-air) carries it. The example addon's [`GasTankBlock`](https://github.com/west3436/zas-cubed/blob/main/example-addon/src/main/java/io/github/west3436/zas/example/GasTankBlock.java) does this.
- **ZAS³'s own pipe parts provide it,** so your pipe or machine can join a pipe network: any face of a pipe, the face a cap points at, a valve's ends, the bottom of a connector port, a device's pipe faces. `contents()` is the whole network behind that face. `fill` stops at 4,500 kPa. A shut valve offers it and holds nothing. Canisters and radiator pipe don't offer it.
- **Don't provide `IGasHandler` and Mekanism's chemical handler on the same block.** With Mekanism installed, ZAS³ gives a block that provides only one of the two the other, converting at [1 mB to 1 L](Mekanism#amounts). A block that provides both is left alone.

## Keeping a zone: pins

A zone whose air matches the open air can be dissolved, unless it holds a gas at half its lowest hazard threshold or more. To keep one for a room your block looks after, pin it. Pinning a point in a sealed room with no zone forms one there.

```java
SourceId owner = SourceId.of("mymod", "habitat/" + pos.getX() + "_" + pos.getY() + "_" + pos.getZ());
ZonePins.pin(level, Vec3.atCenterOf(pos.above()), owner).thenAccept(result -> {
    // result.outcome(): ZONE (result.zone() names it), OPEN, UNRESOLVED or ABSENT
});
// When the block is removed:
ZonePins.unpin(level, owner);
```

- **One owner id per holder.** A zone stays pinned while any owner pins it. Pinning again under the same id changes nothing, so it's safe to pin whenever your block loads.
- **`OPEN`:** nothing was pinned. Pin again once the room is sealed. `UNRESOLVED` means an unloaded chunk.
- Pins are saved with their zone. **Without ZAS³** a pin completes at once with `ABSENT`.

## Zone events

Fired on `NeoForge.EVENT_BUS`, on the server thread, when the atmos tick that caused them is applied. Each has `level()`, `zone()` and `pos()`.

| Event | When |
|---|---|
| `ZoneCreatedEvent` | A zone formed, from gas added to a sealed room or a pin |
| `ZoneMergedEvent` | Two zones became one. `zone()` survives, `absorbed()` is gone |
| `ZoneSplitEvent` | A zone was cut in two. `remnant()` is the new one, with no `ZoneCreatedEvent` |
| `ZoneBreachedEvent` | A sealed zone gained an opening to the open air |
| `ZoneSealedEvent` | A breached zone lost its last opening |
| `ZoneDissolvedEvent` | A zone is gone with its gas, not by merging |
| `ZonePausedEvent` | A zone stopped being simulated, say because part of it unloaded |
| `ZoneResumedEvent` | A paused zone is simulated again |
| `ZoneRelocatedEvent` | A zone arrived where a mover put its blocks. `from()` and `fromDimension()` say where it was. See [Moving blocks with their air](#moving-blocks-with-their-air) |

```java
@SubscribeEvent
public static void onBreach(ZoneBreachedEvent event) {
    alarms.sound(event.level(), event.pos());
}
```

Listen for the event you want: `ZoneLifecycleEvent` is only their base. A zone coming back from disk fires `ZoneResumedEvent`, with no `ZonePausedEvent` before it after a restart, so treat the two as a state to follow, not a pair to count. `OpenAirGasEvent` reports gas sent to or taken from the open air.

## Blocks that decide what they seal

ZAS³ works out what a block seals from its collision shape. A block that decides for itself, such as an airlock, gives a seal provider:

```java
event.registerBlock(
        ISealProvider.BLOCK,
        (level, pos, state, blockEntity, context) -> () ->
                Optional.of(blockEntity instanceof AirlockEntity airlock && airlock.isOpen()
                        ? SealGeometry.OPEN
                        : SealGeometry.SEALED),
        MY_AIRLOCK.get());

// Whenever the answer changes without a block state being written:
BlockGeometry.markDirty(level, pos);
```

- **The answer** is a `SealGeometry`: the gas-tight faces, the faces that keep zones apart while passing gas (as a door's do), and the volume, 0 to 1,000 L. A block of 0 L seals every face. An empty `Optional` means "use the collision shape".
- **It is kept** until the block state is written or you call `markDirty`. The change reaches zones at the next atmos tick.
- **A datapack [geometry override](Datapack-Geometry-and-Heat) wins,** and the provider isn't called.
- **Register at any priority but the lowest.**

**A block whose shape depends on its data:** give it `BlockBehaviour.Properties.dynamicShape()`. ZAS³ then reads the shape in the level at each position, keeps it until the state is written or you call `markDirty`, and doesn't follow it while it animates. Give an animated block a seal provider that answers with the state it settles into.

## Supplying a dimension's air

A mod can give a dimension its open air from code, such as a planet's thin air or a temperature that follows the time of day:

```java
ResourceKey<Level> dimension = ResourceKey.create(
        Registries.DIMENSION, ResourceLocation.fromNamespaceAndPath("mymod", "mars"));
AmbientProviders.register(
        ResourceLocation.fromNamespaceAndPath("mymod", "mars_air"),
        dimension,
        level -> new AmbientDefinition(
                Map.of(ResourceLocation.fromNamespaceAndPath("zas", "carbon_dioxide"), 0.6),
                210 + 20 * Math.sin(level.getTimeOfDay(1) * 2 * Math.PI)));
```

`AmbientDefinition` holds partial pressures in kPa and a temperature in K. `AmbientDefinition.vacuum(temperature)` and `standardAir(temperature)` cover the common cases.

- **Who wins:** a datapack [ambient](Datapack-Ambients) for the dimension, then a provider, then a seed, then standard air. Return `null` to give nothing for now.
- **Two providers for one dimension:** the higher priority wins; a tie goes to the alphabetically first mod id. ZAS³ logs a warning naming them.
- **Timing:** called once per atmos tick of its dimension, on the server thread, even while a datapack overrides it. Don't load chunks from it.
- **A provider answers for the whole dimension.**
- **Without ZAS³** it's never called.

**Seeding from another mod's data.** A mod that reads someone else's description of a dimension, such as a space mod's planet list, registers a seed instead of a provider. A seed is asked about every dimension and answers `null` for the ones its data doesn't cover:

```java
AmbientSeeds.register(
        ResourceLocation.fromNamespaceAndPath("mymod", "planets"),
        level -> {
            MyPlanet planet = MyPlanets.of(level.dimension());
            if (planet == null) {
                return null;
            }
            return planet.hasAir()
                    ? AmbientDefinition.standardAir(planet.kelvin())
                    : AmbientDefinition.vacuum(planet.kelvin());
        });
```

- **Timing:** once per atmos tick of each dimension, on the server thread.
- **Several seeds:** asked in order of id; the first answer that isn't `null` applies.
- **If it throws,** its last answer for the dimension stays.

## Working with a space mod

What an adapter between ZAS³ and another mod's oxygen system needs. The [Ad Astra](Ad-Astra) adapter in the ZAS³ repository uses exactly these.

```java
AtmospherePreset preset = Atmospheres.preset();                        // NORMAL or HARDCORE
boolean inAZone = Atmospheres.zoneTouches(level, pos);                 // the block, or one of its six neighbours
boolean burns = Fires.canBurnIn(Atmospheres.at(level, pos).mixture()); // enough O₂ for a flame
```

- **Is there oxygen here?** Answer the other mod's check with `Breathing.of(entity).canBreathe()`.
- **Leave zones alone:** skip the other mod's world effects (freezing water, killing plants) where `zoneTouches` is true. It's one lookup, and safe to call per block.
- **Their breathable areas:** register a `LocalAtmosphereProvider` with `LocalAtmospheres`. Outside zones, living things at a point it answers for are in that air as far as breathing and hazards go. Atmosphere queries still report the open air, and no gas exists there. To show a player the air at a point there, ask `LocalAtmospheres.at(level, point)` beside the atmosphere query: it is null wherever the atmosphere itself applies.
- **Their planets:** register an [ambient seed](#supplying-a-dimensions-air).
- **Their suits:** ship [protection data](Datapack-Life-Support#protection), and provide `IInternalSupply.ITEM` for the piece that holds the oxygen. Answer true from its `alwaysOn()` if the suit has no switch of its own: it's then breathed whenever the wearer's breathing is sealed, without the internals key.
- **Without ZAS³** the preset is `NORMAL`, no zone touches anything, `canBurnIn` uses the default minimums, and providers and seeds are never asked.

## Moving blocks with their air

For a mod that moves a box of blocks: a ship that takes off, a structure picked up and set down, a sub-level moved to a plot far away. Each room wholly inside the box goes with the blocks, within a dimension or into another, with or without a quarter turn. It arrives with the same moles of each gas, the same temperature and the same pins. Nothing breaches, vents or pushes on the way, and an entity you carry along keeps breathing and isn't hurt.

```java
RelocationTicket ticket = Relocations.begin(level, box, SourceId.of("mymod", "ship"));
// Copy the blocks, block entities and entities, then take them away and set them down,
// each block state turned with destination.rotation().
Destination destination = new Destination(targetLevel, pivot, target, Rotation.CLOCKWISE_90);
Relocations.complete(ticket, destination).thenAccept(result -> {
    // result.outcome(): MOVED, or why nothing moved
    // result.zones(): each room's id before and after
    // result.left(): rooms the box cut through, which stayed
});
```

- **Order:** begin before any block changes, and complete once every block is in place, in the same game tick if you can. Begin and complete may be called in the same tick. Or `cancel(ticket)` if the move doesn't happen.
- **Where blocks go:** `Destination` puts the block at `pivot` at `target` and turns the rest about it, as a structure template is placed. `Destination.offset(level, offset)` is a move without a turn. The far plot of a sub-level mod is a same-level move, so a `Destination` from the world position to the plot covers it.
- **Rooms the box cuts through** stay, and react to the blocks leaving as to any change: a hangar the box cuts loses the cells of the ship's hull and keeps its air. A room that lands where another room was takes those cells, and that room keeps its gas.
- **Take blocks away without breaking them.** `setBlock(pos, AIR, UPDATE_ALL)` breaks them as a player would: a chest spills what you also copied, and the top of a door or a torch on a wall drops before its own turn. Instead, for each block top down, `removeBlockEntity(pos)`, then set air with `UPDATE_CLIENTS | UPDATE_KNOWN_SHAPE | UPDATE_SUPPRESS_DROPS | UPDATE_MOVE_BY_PISTON`. Set the blocks down with the same flags, load their data, schedule the block and fluid ticks they were waiting for (or a pressed button stays pressed), and only then tell the neighbours at both sites, once. The example addon's [`ShipMover`](https://github.com/west3436/zas-cubed/blob/main/example-addon/src/main/java/io/github/west3436/zas/example/ShipMover.java) does all of this.
- **Block entities** that hand gas back to the world when removed check `Relocations.isMoving(level, pos)` and keep it, since you carry their data. ZAS³'s own pipes, devices and canisters do, so copy each block entity's data before you remove its block. `BlocksMovedEvent` fires when you complete, so a block that links to others by position can follow them; ZAS³'s controllers do.
- **Events:** each room fires `ZoneRelocatedEvent` where it arrives, with its id there, `from()` and `fromDimension()`.
- **Refusals:** a move fails whole, with the reason in the outcome: `PAUSED` (a room or the dimension is paused), `BUSY` (another move holds a room), `TOO_LARGE` (more cells than [`relocation_max_cells`](Server-Configuration#atmos-the-simulation)), `UNLOADED` (a chunk isn't loaded; at complete the ticket stays open, so complete again), `TIMED_OUT` (not completed within `relocation_timeout_seconds`) and `ENDED`.
- **A save or a restart** mid-move loses and doubles nothing: until it completes, the rooms are saved where they started, and a restart cancels the ticket. Once they have left, the destination's data holds them until they arrive.
- **Threads:** server thread only. Futures complete when the atmos tick that applies the step is applied.
- **Blocks shown elsewhere:** to name a position to a player, `Relocations.shownAt(level, point)` gives where the world shows it: on a sub-level, where the sub-level is now; anywhere else, the point itself. It works on either side.
- **Without ZAS³** every step completes at once with `ABSENT`, and `isMoving` is false.

## Fire

A fire in a zone burns as hotspots, one per block: a vanilla fire, or a `zas:gas_fire` block in mid-air. `Fires` finds them, starts them and puts them out.

```java
// Ignite the gas at a block (server thread):
Fires.ignite(level, pos, SourceId.of("mymod", "igniter")).thenAccept(ignition -> {
    // ignition.outcome(): IGNITED or BURNING (ignition.hotspot() is the fire),
    // NOT_FLAMMABLE, NO_SPACE, OPEN, PAUSED or ABSENT
});
// Put out every fire in a box of up to 4,096 blocks, now (server thread):
int removed = Fires.extinguish(level, pos.offset(-1, -1, -1), pos.offset(1, 1, 1));
// Ask, from any thread:
boolean burning = Fires.isBurning(level, zone);
```

- **An ignition** tries the block, then its six neighbours, and starts a fire at the first plain air in a zone whose gas will burn.
- **Putting out** leaves the gas, so a fire nearby can spread back.
- **Events:** `FireIgnitedEvent` when a zone's first fire appears and `FireExtinguishedEvent` when its last goes.
- **To make a block that ignites gas,** add it to [`#zas:ignition_sources`](Datapack-Tags).
- **Without ZAS³** ignitions complete at once with `ABSENT`.

## Reactions in code

A datapack [reaction](Datapack-Fire-and-Reactions#reactions) can name a type your mod implements. Register it during setup with `Reactions.registerType(id, type)`. The definition's conditions decide whether it runs, and your type works out the amounts. A type that throws, or names a gas the server lacks, changes nothing that step.

## Sound on the client

`ClientSounds` plays looping sounds and says how much thin air muffles a sound. It refers to no client-only class, so it's safe in code a server also loads.

```java
// A machine's hum, from a client tick, for as long as it runs:
if (machine.isRunning()) {
    ClientSounds.loop(new LoopRequest(
            pos.immutable(), MY_HUM.value(), SoundSource.BLOCKS,
            pos.getX() + 0.5, pos.getY() + 0.5, pos.getZ() + 0.5,
            0.4f, 1.0f, 8.0));
}
// A one-shot of your own, quietened by thin air:
level.playLocalSound(pos, MY_CLANK.value(), SoundSource.BLOCKS, 0.8f * (float) ClientSounds.thinAir(), 1.0f, false);
```

- **A request is a lease** of 4 game ticks. Keep asking every tick while the sound should play.
- **At most 8 loops** play on a client, across every mod: the loudest at the player.
- **The range is the request's.** The volume falls in a straight line to 0 there. Use a mono sound.
- **Only fade your own sounds.** Leave vanilla's alone.
- **Without ZAS³**, and on a server, `thinAir()` is 1 and loops play nothing.

## Display units

The API's values are always in kPa and K. `DisplayUnits` converts what you show to the player's [chosen units](Client-Configuration):

```java
String shown = String.format("%.1f %s", DisplayUnits.pressure(kpa), DisplayUnits.pressureSymbol());
```

`DisplayUnits.reading(value, decimals)` gives a reading's digits as the HUD and the analyzer write them: a trace, above zero and under 0.1, keeps two significant figures, so a little of a gas doesn't read as none.

Without ZAS³, and on a server, the answers are in kPa and °C.

## If your code throws

ZAS³ catches what your provider, handler, reaction type, capability or event listener throws, and the server carries on. That code is skipped for the atmos tick and called again the next. The fault is logged at most once a minute per source.

- An ambient provider's last good answer stands while it throws.
- A life support or supply that throws gives nothing for that call: the wearer is exposed, or breathes the room.
- A slot provider that throws is skipped for that check: what it gave before it threw still counts.
- To limit your own logging the same way, ask `ThirdPartyFaults.shouldLog(source)` before you log.

## Versioning

The API has its own version, separate from the mod's. From 1.0, it follows semantic versioning: a binary-incompatible change needs a new major version, and anything removed is deprecated first, for at least one minor version. CI checks every build against the last release with japicmp.
