# Javadoc

**Not on Maven Central yet.** The API's javadoc jar will be published there with the API, as `io.github.west3436:zas-api`, at 1.0.0. Until then it's attached to each [GitHub release](https://github.com/west3436/zas-cubed/releases). IDEs such as IntelliJ IDEA and Eclipse download it with the dependency and show it inline. This page will link to the hosted javadoc once it exists.

Until then:

- **Read it in the source.** Every public type and method in [`zas-api`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api) has javadoc, including which threads may call it and what it does without ZAS³ installed.
- **Build it yourself:** clone the repository and run `./gradlew :zas-api:javadoc`. The pages are written to `zas-api/build/docs/javadoc/`.

## Packages

| Package | Holds |
|---|---|
| [`api`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api) | Thread annotations, `ThirdPartyFaults` |
| [`api.atmosphere`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/atmosphere) | `Atmospheres` queries, `AtmosphereSample`, `ZoneInfo`, `AtmospherePreset` |
| [`api.mutation`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/mutation) | `GasMutations`, `HeatMutations`, `ZonePins`, `BlockGeometry`, `SourceId` |
| [`api.gas`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/gas) | `GasMixture`, `GasParcel`, `GasProperties`, `GasTags`, `StandardAir` |
| [`api.life`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/life) | `Breathing`, `Breathability`, `Hazard`, `HazardHandlers`, `LocalAtmospheres` |
| [`api.capability`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/capability) | `IGasHandler`, `ILifeSupport`, `IInternalSupply`, `ISealProvider`, `SealGeometry` |
| [`api.environment`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/environment) | `AmbientProviders`, `AmbientSeeds`, `AmbientDefinition` |
| [`api.fire`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/fire) | `Fires`, `Ignition` |
| [`api.reaction`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/reaction) | `Reactions`, `ReactionType` |
| [`api.event`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/event) | Zone events, fire events, `HazardTickEvent`, `OpenAirGasEvent` |
| [`api.client`](https://github.com/west3436/zas-cubed/tree/main/zas-api/src/main/java/io/github/west3436/zas/api/client) | `ClientSounds`, `DisplayUnits` |

See the [API guide](API-Guide) for how they fit together.
