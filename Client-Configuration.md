# Client configuration

## `zas-client.toml`

Each player's own file, in `config/`. The simulation works in kPa and K. These keys only change what this client shows.

| Key | Default | Choices |
|---|---|---|
| `[units] pressure` | `KPA` | `KPA`, `ATM`, `BAR`, `PSI` |
| `[units] temperature` | `CELSIUS` | `KELVIN`, `CELSIUS`, `FAHRENHEIT` |
| `[hud] side` | `RIGHT` | `RIGHT`, `LEFT`: the edge of the screen the [alerts](HUD-and-Sounds) are on. `OFF` hides them |
| `[hud] offset` | `0` | Pixels to move the alerts down, or up if negative. They stay on the screen |
| `[effects] tumble` | `true` | `true`, `false`: whether players and mobs a breach flings [tumble](Airflow#tumbling) |

The units apply to the [HUD](HUD-and-Sounds), device windows, item tooltips, the debug overlay, [Jade](Jade)'s readouts and the [JEI and EMI](JEI-and-EMI) pages. [Commands](Commands) and other server messages always report kPa and K.

## Keys

Both are under **Atmospherics** in Controls.

| Key | Default | Does |
|---|---|---|
| Toggle internals | `I` | Starts or stops breathing from a tank. See [Suits and internals](Suits-and-Internals) |
| Toggle magnetic boots | `B` | Switches the [magnetic boots](Magnetic-Boots) you wear |

## `zas-common.toml`

Shared by client and server, in `config/`.

| Key | Default | Meaning |
|---|---|---|
| `worker_threads` | `1` | **Restart-only.** Simulation worker threads, 1 to 16. Read when a server, or a singleplayer world, starts |
