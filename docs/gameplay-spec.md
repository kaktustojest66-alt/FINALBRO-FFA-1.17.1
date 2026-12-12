# FINALBRO FFA — gameplay specification

## Direction
An original Anarchy-style FFA experience for Minecraft 1.17.1. The server should feel like Minecraft survival combat, with a clear custom identity and fast return to the action.

## Core loop
1. Players enter the arena at the configured spawn.
2. Players can leave spawn protection and fight other players.
3. Kills and deaths are recorded by the server.
4. On death, the player returns to the configured spawn.
5. Players can rejoin combat quickly without unnecessary menus or delays.

## First implementation milestones
- Reliable spawn management.
- Join and respawn flow.
- Kill/death statistics.
- Configurable combat and spawn rules.
- Admin commands with permission checks.
- Clear logging and safe handling of missing/invalid config values.

## Later milestones (not implemented yet)
- Kits and kit cooldowns.
- Combat tag / logout handling.
- Scoreboard and tab integration.
- Menus and leaderboards.
- Events and optional economy integration.
- Arena reset or map rotation, if the final design needs it.

## Design constraints
- Preserve normal 1.17.1 combat and movement unless a deliberate gameplay rule says otherwise.
- Do not add heavy repeating tasks when event-driven logic is sufficient.
- Avoid loading chunks just to update cosmetic or statistical information.
- Make gameplay values configurable rather than hard-coding them.
- Third-party plugin integrations must be optional, not mandatory for the core plugin.

## Reference material
User-provided videos and screenshots will be used to identify desired layouts and mechanics. FINALBRO will use its own names, configuration, code and visual assets rather than copying another server's proprietary branding or assets.
