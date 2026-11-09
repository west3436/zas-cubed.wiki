# API guide

ZAS³'s API (mod id `zas`) lets other mods read the atmosphere, move gas and heat, supply a dimension's air, add hazards, protect wearers and react to zone events. It is a library jar that your mod nests (jar-in-jar), so your mod can call it whether or not ZAS³ is installed. Without ZAS³ every call has a safe answer, given in each section below.

- **Source:** [`zas-api`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api) on GitHub. Every public type has javadoc. See [Javadoc](API-Javadoc).
- **Example:** [`example-addon`](https://github.com/west3436/zas-cubed/tree/main/example-addon) is a small mod built on the API alone, with a working example of each extension point.
- **Units:** pressures in kPa, temperatures in K, amounts in mol, volumes in L.

## Getting the API

The API will be published to Maven Central as `io.github.west3436:zas-api`, with sources and javadoc jars, at 1.0.0. Until then its jars are attached to each [GitHub release](https://github.com/west3436/zas-cubed/releases).

> **Before 1.0.0** Maven Central has only snapshots, built from `main`. They change without notice, and Sonatype deletes them after 90 days. The API is `0.x`, with no compatibility guarantee, until 1.0.0.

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
    implementation 'io.github.west3436:zas-api:0.1.0-SNAPSHOT'

    // Nest the API with the range [your version, next major).
    jarJar('io.github.west3436:zas-api') {
        version {
            strictly '[0.1.0-SNAPSHOT,1.0)'
            prefer '0.1.0-SNAPSHOT'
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
- **Tanks:** an item holding breathable gas returns an `IInternalSupply` from `internalSupply()`: its `contents()`, its `distributionPressure()` and `draw(moles)`, which must change what `contents()` answers next. Internals look in the armor slots (chest first), the offhand, the hotbar and the entity itself, and breathe from the first that holds at least its distribution pressure.
- **Coverage:** each slot covers a share of the body (by default head 0.3, chest 0.4, legs 0.2, feet 0.1). An entity's own life support covers all of it. See [Suits and internals](Suits-and-Internals#how-protection-adds-up).
- **Items you can't change** can get the same parts from [protection data](Datapack-Life-Support#protection).
- **Without ZAS³** the capabilities exist but nothing reads them.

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
- **What it does is yours.** `[hazards]` settings and `HazardTickEvent` don't reach it.
- **Not called** for creative and spectator players, or a dead entity.

## Blocks that store gas

A block that stores gas provides `IGasHandler`, so pipes can fill and drain it. The context is the face asked about, or null.

```java
event.registerBlockEntity(IGasHandler.BLOCK, MyBlocks.TANK_ENTITY.get(), (tank, side) -> tank);
```

- **Methods:** `contents()` (moles, temperature, volume), `fill(gas, action)` (returns what it took) and `drain(moles, action)` (returns what it gave). `Action.SIMULATE` changes nothing.
- **Pipes connect to it.** A [pipe](Pipe) grows an arm toward it, and a device connects on the faces it would join a pipe on. A canister connects only to a connector port. The handler doesn't join the network.
- **Transfers:** each atmos tick the pipe moves each gas toward equal concentration on both sides, as far as your handler allows. ZAS³ asks for `contents()` every atmos tick, so keep it cheap.
- **Conservation:** gas is conserved as long as your return values are true.
- **If it comes or goes,** call `level.invalidateCapabilities(pos)`.

## Keeping a zone: pins

A zone whose air matches the open air can be dissolved. To keep one for a room your block looks after, pin it. Pinning a point in a sealed room with no zone forms one there.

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

- **The answer** is a `SealGeometry`: the gas-tight faces, the faces that keep zones apart while passing gas (as a door's do), and the volume, 0 to 1,000 L. An empty `Optional` means "use the collision shape".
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

- **Who wins:** a datapack [ambient](Datapack-Ambients) for the dimension, then a provider, then standard air. Return `null` to give nothing for now.
- **Two providers for one dimension:** the higher priority wins; a tie goes to the alphabetically first mod id. ZAS³ logs a warning naming them.
- **Timing:** called once per atmos tick of its dimension, on the server thread, even while a datapack overrides it. Don't load chunks from it.
- **A provider answers for the whole dimension.**
- **Without ZAS³** it's never called.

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

Without ZAS³, and on a server, the answers are in kPa and °C.

## If your code throws

ZAS³ catches what your provider, handler, reaction type, capability or event listener throws, and the server carries on. That code is skipped for the atmos tick and called again the next. The fault is logged at most once a minute per source.

- An ambient provider's last good answer stands while it throws.
- A life support or supply that throws gives nothing for that call: the wearer is exposed, or breathes the room.
- To limit your own logging the same way, ask `ThirdPartyFaults.shouldLog(source)` before you log.

## Versioning

The API has its own version, separate from the mod's. From 1.0, it follows semantic versioning: a binary-incompatible change needs a new major version, and anything removed is deprecated first, for at least one minor version. CI checks every build against the last release with japicmp.
