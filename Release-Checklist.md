# Release checklist

What to run before each release, on the release commit. Add a row to [Results](#results) for each run.

- **[Exploit checklist](#exploit-checklist):** no way to make gas.
- **[Compatibility matrix](#compatibility-matrix):** ZAS³ runs beside common performance mods.
- **[After the release](#after-the-release):** point the API check at the new release.

The requirements behind them are archived: [exploit checklist](https://github.com/west3436/zas-cubed/blob/128e69fe9056e122f5cc8b095d8cca84e51592e4/docs/requirements/90-non-functional.md#nfr-012--exploit-checklist) and [compatibility matrix](https://github.com/west3436/zas-cubed/blob/128e69fe9056e122f5cc8b095d8cca84e51592e4/docs/requirements/90-non-functional.md#nfr-025--compatibility-matrix).

## Exploit checklist

Gas may only change through the simulation's [sources and sinks](https://github.com/west3436/zas-cubed/blob/128e69fe9056e122f5cc8b095d8cca84e51592e4/docs/requirements/10-simulation-core.md#core-036--conservation-invariant). An item passes if the gas totals match and the invariant checker ([`/zas checker`](Commands#checking-the-simulation)) reports nothing unexplained. Ambient harvesting and supply from paused zones are sources by design, so they aren't failures.

The checker compares zones and doesn't see gas in pipes, so a clean report says nothing about them. Each item therefore also totals the gas itself: by the steps below for saving and quitting, and with the test helper `GasCensus` for the items with pipes.

Four of the five items are GameTests, which CI also runs on every PR:

```
./gradlew runGameTestServer -x :example-addon:runGameTestServer
```

Check the log for `All N required tests passed`, once per server. The exit code alone doesn't prove the server started.

| Item | GameTests, all named `nfr_012_...` |
|---|---|
| Pipes across chunk borders | `ExploitChecklistTests`: `gas_moved_along_pipes_across_a_chunk_border_is_conserved`. `PipeSaveTests`: `a_save_writes_both_sides_of_a_network_as_it_is_now` |
| Chunk unloads and reloads during transfers | `PipeSaveTests`: `chunks_unloading_during_a_transfer_make_no_gas`, and the tests that a network, canister, device port or portable `keeps_what_it_lost_since_its_chunk_last_saved`, `a_network_stops_changing_a_chunk_that_has_left_full_status`, `gas_reaching_a_chunk_that_has_left_full_status_is_saved` |
| Canister swapping | `ExploitChecklistTests`: `swapping_canisters_on_a_network_makes_no_gas`, `mining_a_releasing_canister_makes_no_gas` |
| Door cycling | `ExploitChecklistTests` in `zas`: `cycling_a_door_makes_no_gas` |
| Saving and quitting mid-transfer | None: it needs a real restart. Run the steps below |

Gas on its way into a zone as the zone pauses is voided by design, so the unload test counts what the ledger says was voided. It can lose gas this way but can't make any.

### Saving and quitting mid-transfer

Needs a dedicated server and its console, and no client.

1. In `zas-atmos/run`, set `level-type=minecraft\:flat` in `server.properties`, and start a new world with `./gradlew :zas-atmos:runServer`. Enter `stop` once it has started. In `config/zas-server.toml`, set `conservation_checker = true`.
2. Start the server again, and enter these. They build a sealed room in one chunk, with a vent in its floor on test power, fed along pipes across the chunk border by a canister of 900 mol of nitrogen:

   ```
   forceload add 0 0 31 15
   fill 18 -61 1 22 -57 5 minecraft:stone hollow
   setblock 20 -61 3 zas_atmos:vent[facing=up,mode=off]{Mode:"off",External:5000.0d,Internal:0.0d,TestPowered:1b}
   fill 10 -62 3 20 -62 3 zas_atmos:pipe
   setblock 10 -61 3 zas_atmos:connector_port
   setblock 10 -60 3 zas_atmos:canister{Gas:{T:293.15d,Moles:{"zas:nitrogen":900.0d}}}
   zas gas add 20 -59 3 zas:nitrogen 1
   ```

3. Wait 2 seconds, then read the starting total, **T₀**: the total `mol` from `zas zone at 20 -59 3`, plus the nitrogen from `data get block <pos> Gas.Moles` at each of the 14 network blocks: `20 -61 3`, `10 -61 3`, `10 -60 3`, and `<x> -62 3` for each `<x>` from 10 to 20.
4. Start the transfer: `data merge block 20 -61 3 {Mode:"blow"}`.
5. Wait about 5 seconds, then enter `stop`, which saves and quits.
6. Start the server again. Stop the transfer with `data merge block 20 -61 3 {Mode:"off"}`, and wait 3 seconds so that nothing is in flight.
7. Read the total again, as in step 3. **It must equal T₀ to within 0.02 mol**, the precision `zas zone at` prints.
8. Run `zas checker report`. **It must say `conserved (0 violations)`.** The report is only the last atmos tick's, so also search `logs/latest.log`: **it must have no line containing `Conservation:`.**
9. Run `zas audit 0 -64 0 31 -50 15`. **It must say `no differences`.**
10. Repeat steps 4 to 9 once, so that the second load also starts from a saved mid-transfer world.

### Crashes aren't covered

`stop` writes every chunk at one moment. A crash doesn't, and a network's chunks save their shares separately, so a crash can bring back more gas than went in. On 2026-11-05, with a transfer across a chunk border and the two chunks' saves kept 5 s apart, five killed servers came to +242, +201, +135, +56 and −151 mol. Six killed with nothing done to keep the saves apart came to −4 to −100 mol.

## Compatibility matrix

ModernFix, FerriteCore, Lithium and Sodium, NeoForge builds. The first three join a run's classpath only with `-Pcompat.matrix=true`, and never go into a jar. Check for newer builds first: the versions are in the `compatMatrix` block of `zas-atmos/build.gradle`, Sodium's in its comment.

### Headless

```
./gradlew :zas-atmos:runGameTestServer -Pcompat.matrix=true
```

Runs every GameTest of both mods, S-01 to S-04 included, on a dedicated server with ModernFix, FerriteCore and Lithium. Check the log for `All N required tests passed`: the exit code alone doesn't prove the server started. `nfr_025_the_matrix_mods_are_loaded` fails if the mods aren't loaded.

Sodium isn't in this run: a dedicated server doesn't load it, and all its mixins are client mixins. Only the client launch below exercises it.

The [Compatibility matrix](https://github.com/west3436/zas-cubed/actions/workflows/compat-matrix.yml) workflow does the same on GitHub every night, or when you choose **Run workflow** there.

### Client launch

CI has no client, so this runs on a desktop. It's the only run with all four mods. Put the four jars (the versions in `zas-atmos/build.gradle`, from Modrinth) in `zas-atmos/run/mods`, as a player would, and run:

```
./gradlew :zas-atmos:runClient
```

Not `-Pcompat.matrix=true`: on the dev classpath Sodium's NeoForge jar, a wrapper around the real mod, is picked in its place, and Sodium never loads. Empty `run/mods` afterwards.

1. The title screen appears, and the Mods screen lists ModernFix, FerriteCore, Lithium, Sodium, ZAS³ and ZAS³ Atmospherics.
2. Create a creative world. It loads with no crash and no error screen.
3. Build a stone room, 3 × 3 × 3 inside, stand in it, and run `/zas gas add ~ ~ ~ zas:oxygen 100`. The chat says the gas was added.
4. Place a pipe, a canister and a vent, and open the canister's and the vent's screens.
5. Quit to the title screen. The game keeps running with no crash.

## After the release

If the release has a new API version, set three lines in `gradle.properties` to it, so that builds check the API against what was just released:

| Line | Set it to |
|---|---|
| `api_baseline_version` | The API version released, such as `0.2.0` |
| `api_baseline_tag` | The tag of the release that has that jar, such as `v1.0.0`. Tags follow the mod's version, which can differ from the API's |
| `api_baseline_sha256` | The line for `zas-api-<version>.jar` in the release's `SHA256SUMS.txt` |

`./gradlew :zas-api:apiCompat` then downloads that jar from the release and compares.

## Results

### Exploit checklist

| Date | Commit | Run by | GameTests | Saving and quitting | Notes |
|---|---|---|---|---|---|
| 2026-11-05 | `ce517988` with this checklist | Claude | All 426 and all 789 passed | 2023.420 mol, then 2023.417 and 2023.423. Conserved, no differences | Not a release commit |
| 2026-11-09 | `b50eb857` (0.1.0) | Claude | All 514 and all 1028 passed | 2023.420 mol, then 2023.421 and 2023.417. Conserved, no `Conservation:` lines, no differences, both times | Port 25706, new flat world, default configs. Console via the `createServerLaunchScript` command, since Gradle doesn't pass console input on |
| 2026-11-11 | `de8f8c70` (1.0.0) | Claude | All 552 and all 1077 passed | 2023.420 mol, then 2023.421 and 2023.417. Conserved, no `Conservation:` lines, no differences, both times | As for 0.1.0: port 25706, new flat world, default configs |
| 2026-11-12 | `0af019ec` (1.1.0) | Claude | All 556 and all 1141 passed | 2023.420 mol, then 2023.421 and 2023.426. Conserved, no `Conservation:` lines, no differences, both times | As for 1.0.0. Run on this machine, on `0cf9a163`, whose tree is the release commit's: GitHub Actions wasn't running jobs |
| 2026-11-17 | `eff80485` (1.2.0) | Claude | All 1162 passed, both mods on one server ([Full GameTests](https://github.com/west3436/zas-cubed/actions/runs/44222841675)) | 2023.420 mol, then 2023.421 and 2023.419. Conserved, no `Conservation:` lines, no differences, both times | Port 25741, new flat world, default configs. Run on this machine, on `08b659b2`, whose tree is the release commit's |
| 2026-11-24 | `831d2593` (1.3.0) | Claude | All 568 and all 1239 passed | 2023.420 mol, then 2023.420 and 2023.417. Conserved, no `Conservation:` lines, no differences, both times | Port 25743, new flat world, default configs. Run on this machine, on the head of the release PR ([#556](https://github.com/west3436/zas-cubed/pull/556)), before it was merged. The dedicated server crashed at start, as `runServer` does since [#553](https://github.com/west3436/zas-cubed/pull/553): zas's GameTests load SS13 Framework's test kit, which only the GameTest run has on its classpath. It ran with the test kit added to the launch script's classpath |

### Compatibility matrix

| Date | Commit | Run by | Matrix headless | Client launch | Notes |
|---|---|---|---|---|---|
| 2026-11-09 | `b50eb857` (0.1.0) | Claude | All 1028 passed; ModernFix, FerriteCore and Lithium loaded | All 5 steps passed with ModernFix 5.27.27, FerriteCore 7.0.3, Lithium 0.15.4 and Sodium 0.8.13 | The four mods from `run/mods` (see Client launch). A local helper mod drove the client. These were the newest builds |
| 2026-11-11 | `de8f8c70` (1.0.0) | Claude | All 1077 passed; ModernFix, FerriteCore and Lithium loaded | All 5 steps passed with ModernFix 5.27.27, FerriteCore 7.0.3, Lithium 0.15.4 and Sodium 0.8.13 | As for 0.1.0. These were still the newest builds |
| 2026-11-12 | `0af019ec` (1.1.0) | Claude | All 1141 passed; ModernFix, FerriteCore and Lithium loaded | All 5 steps passed with ModernFix 5.27.27, FerriteCore 7.0.3, Lithium 0.15.4 and Sodium 0.8.13 | As for 1.0.0, on `0cf9a163`. These were still the newest builds |
| 2026-11-17 | `eff80485` (1.2.0) | Claude | All 1162 passed; ModernFix, FerriteCore and Lithium loaded ([run](https://github.com/west3436/zas-cubed/actions/runs/44222838136), second attempt: the first ran out of heap) | All 5 steps passed with ModernFix 5.27.27, FerriteCore 7.0.3, Lithium 0.15.4 and Sodium 0.8.13 | As for 1.1.0, on `08b659b2`. These were still the newest builds |
| 2026-11-24 | `831d2593` (1.3.0) | Claude | All 1239 passed; ModernFix, FerriteCore and Lithium loaded. On this machine, with the build's 6 GB heap, which was enough | Pending: needs a person. Until the test kit is on `runClient`'s classpath, creating a world is expected to crash as `runServer` does | On the head of [#556](https://github.com/west3436/zas-cubed/pull/556), as for the exploit checklist. ModernFix 5.27.27, FerriteCore 7.0.3, Lithium 0.15.4 and Sodium 0.8.13 were still the newest builds |
