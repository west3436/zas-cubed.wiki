# KubeJS

With [KubeJS](https://modrinth.com/mod/kubejs) installed, a pack's server scripts hear ZAS³'s events, read and change the air, and give gases hazards and dimensions their open air. Nothing is needed but both mods: the adapter is inside the ZAS³ jar and turns itself on.

| | |
|---|---|
| Supported | KubeJS 2101.7.0-build.131 and newer, for Minecraft 1.21.1 |
| Older KubeJS | The adapter stays off, with one warning in the log. Both mods still run, and a script that names anything on this page fails as for any unknown name |
| No KubeJS | Nothing of the adapter loads |

Everything here is for **server scripts**, in `kubejs/server_scripts`. It works the same with ZAS³ Atmospherics turned off in [`zas_atmos-startup.toml`](Server-Configuration#zas_atmos-startuptoml).

What scripts get is the mod [API](API-Guide), under the same names. That page says what each call does; this one says how a script writes it.

## Writing values

| Value | In a script |
|---|---|
| Id of a gas, dimension, handler or provider | Text: `'zas:oxygen'` |
| Gas tag | Text with a `#`: `'#zas:toxic'` |
| Source of a change | Text, in your pack's namespace: `'mypack:leak'` |
| Block position | `event.pos`, or `[x, y, z]` |
| Point | `new Vec3d(x, y, z)` or `[x, y, z]`. A block position stands for the block's centre |
| Gas to add | `new GasParcel({ 'zas:oxygen': 5 }, 293.15)`: moles by gas, and K. Or `{ moles: { 'zas:oxygen': 5 }, temperature: 293.15 }` |
| Gas to remove | `{ 'zas:oxygen': 5 }`: moles by gas |
| A dimension's air | `new AmbientDefinition({ 'zas:oxygen': 21 }, 293.15)`: kPa by gas, and K. Or `{ partialPressures: { 'zas:oxygen': 21 }, temperature: 293.15 }` |

What a call gives back is read with calls: `sample.pressure()`, `exposure.entity()`, `zone.id()`. Pressures are kPa, temperatures K, heat J.

## Events

Each is a server event of the group `ZasEvents`, fired on the server thread once the atmos tick that caused it is applied.

```js
ZasEvents.zoneBreached(event => {
  console.info('Zone ' + event.zone.value() + ' was breached at ' + event.pos.toShortString())
})
```

| Event | When | Properties |
|---|---|---|
| `zoneCreated` | A zone formed, from gas added to a sealed room or a pin | `level`, `server`, `zone`, `pos` |
| `zoneMerged` | Two zones became one. `zone` survives, `absorbed` is gone | The same, and `absorbed` |
| `zoneSplit` | A zone was cut in two. `remnant` is the new one, with no `zoneCreated` | The same, and `remnant` |
| `zoneBreached` | A sealed zone gained an opening to the open air | `level`, `server`, `zone`, `pos` |
| `zoneSealed` | A breached zone lost its last opening | The same |
| `zoneDissolved` | A zone is gone with its gas, not by merging | The same |
| `zonePaused` | A zone stopped being simulated, say because part of it unloaded | The same |
| `zoneResumed` | A paused zone is simulated again | The same |
| `fireIgnited` | A zone caught fire: its first hotspot appeared | `level`, `server`, `zone`, `hotspot` |
| `fireExtinguished` | A zone stopped burning | `level`, `server`, `zone`, `lastHotspot` |
| `openAirGas` | A change sent gas to the open air, or took gas from it | `level`, `server`, `pos`, `added`, `gas`, `source` |

- `zone`, `absorbed` and `remnant` are zone ids: compare them with `equals`, or hand one to `Atmospheres.zone`.
- `pos` is a block in the zone, or where it was if it is gone. `hotspot` and `lastHotspot` are blocks too.
- `added` is `true` for gas sent to the open air. `gas` has `moles()` by gas id and `temperature()`.
- None can be cancelled: each reports what has happened.
- A zone coming back from disk fires `zoneResumed` with no `zonePaused` before it, so follow the two as a state, not a pair to count.

## Calls

The API's entry points, under their own names. Readings answer at once, from any thread. Changes are for the server thread only, which is where ZAS³'s events run; elsewhere they fail with an error that says so. A change answers later, once the atmos tick that makes it is applied: read the result in `thenAccept`.

| Name | One example |
|---|---|
| `Atmospheres` | `Atmospheres.at(level, pos).pressure()` |
| `Breathing` | `Breathing.of(entity).canBreathe()` |
| `GasMutations` | `GasMutations.add(level, pos, new GasParcel({ 'zas:oxygen': 5 }, 293.15), 'mypack:leak')` |
| `HeatMutations` | `HeatMutations.add(level, pos, 5000, 'mypack:stove')` |
| `ZonePins` | `ZonePins.pin(level, pos, 'mypack:vault')` |
| `Fires` | `Fires.ignite(level, pos, 'mypack:spark')` |

`GasParcel`, `AmbientDefinition` and `StandardAir` are there too, for building arguments.

```js
// Top a room up with oxygen once it is sealed again.
ZasEvents.zoneSealed(event => {
  const sample = Atmospheres.at(event.level, event.pos)
  if (sample.mixture().partialPressure('zas:oxygen') < Breathing.oxygenMinimum()) {
    GasMutations.add(event.level, event.pos, new GasParcel({ 'zas:oxygen': 40 }, 293.15), 'mypack:refill')
      .thenAccept(result => console.info('Added ' + result.moved().moles('zas:oxygen') + ' mol of oxygen'))
  }
})
```

`Atmospheres.at` and `Atmospheres.zoneAt` take a block position or a point: a block position asks about that block, and `new Vec3d(x, y, z)` or `[x, y, z]` about that exact point. Every other call is the API's own.

## A hazard of your own

A handler runs your code when a gas reaches a living entity, at each breath check.

```js
HazardHandlers.register('mypack:radiation', 'mypack:radon', exposure => {
  const dose = exposure.surroundingPressure() * exposure.seconds()
  if (dose > 0.1) {
    exposure.entity().attack(dose)
  }
})
```

`attack(hp)` is KubeJS's own, and works in every supported build. Vanilla's `hurt` isn't open to scripts in the newest builds.

- **For a gas or a gas tag:** `'mypack:radon'`, or `'#mypack:radioactive'` for every gas in the tag.
- **`surroundingPressure()`** is what's around the entity and **`breathedPressure()`** what it breathes, in kPa. They differ behind a filter or on a tank.
- **Scale by `seconds()`,** so the check interval changes smoothness, not speed.
- **At check intervals under half a second,** some of `attack`'s damage is lost: vanilla drops a hit within half a second of one as large.
- **Not called** for creative and spectator players, or a dead entity.
- **Several handlers:** they run in order of id.
- `HazardHandlers.unregister('mypack:radiation')` removes one.

The gas itself is a [datapack gas](Datapack-Gases). For damage, effects and thresholds without code, a [hazard profile](Datapack-Life-Support) is enough.

## A dimension's open air

A provider gives a dimension its open air from code. It is asked once per atmos tick of its dimension, with the level, so its answer can change as the game goes on.

```js
AmbientProviders.register('mypack:mars_air', 'mypack:mars', level =>
  new AmbientDefinition({ 'zas:carbon_dioxide': 0.6 }, 210)
)
```

- **Answers:** `new AmbientDefinition(kPa by gas, K)`, `AmbientDefinition.vacuum(K)`, `AmbientDefinition.standardAir(K)`, or `null` for nothing for now.
- **A datapack [ambient](Datapack-Ambients) beats a provider.** ZAS³ ships one for the Overworld, the Nether and the End, so a provider applies there only if a datapack replaces that file with one that has no atmosphere for the active [preset](Presets). In a dimension with no file, such as another mod's, it applies at once.
- **Then:** what another mod's data says of the dimension, such as [Ad Astra](Ad-Astra#planets)'s planet files, and standard air last.
- **Two providers for one dimension:** the higher priority wins. Give one as a third argument, before the function: `AmbientProviders.register(id, dimension, 10, level => ...)`. The default is 0.
- `AmbientProviders.unregister('mypack:mars_air', 'mypack:mars')` removes one.

## Reloading

`/reload` and `/kubejs reload server-scripts` both run the server scripts again. Just before they run, ZAS³ removes every handler and provider scripts registered, so what is registered afterwards is what the scripts register now: nothing is left from a line you deleted, and nothing is registered twice. Event listeners are KubeJS's own and reload the same way.

A provider that is gone after a reload stops applying at the next atmos tick.

## If a script throws

| Where | What happens |
|---|---|
| Event listener | KubeJS logs it with the script's name and line. Other listeners still hear the event |
| Hazard handler | Skipped for that check, called again at the next. Other handlers still run |
| Ambient provider | Skipped for that atmos tick, and its last good answer stands. A provider that returns nothing at all, where `null` was meant, counts as throwing |
| `thenAccept`, or anything else that follows a change | The change stands. KubeJS logs it, unless the script handles it itself, as with `exceptionally` |

The server carries on in every case. A handler's or provider's error is logged twice, at most once a minute for each: by KubeJS as a script error, with the script's name and line where it knows them, and by ZAS³ with the handler's or provider's id. A callback's is logged by KubeJS alone, at most once a minute for each call and source.
