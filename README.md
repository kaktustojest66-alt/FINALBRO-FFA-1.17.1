# FINALBRO FFA — Minecraft 1.17.1

Custom Anarchy-style Free For All project for **Purpur 1.17.1**.

## Project goals
- Preserve the Minecraft 1.17.1 gameplay feel and Bukkit/Paper plugin compatibility.
- Keep resource usage low: avoid unnecessary ticking, allocations, chunk loads and background tasks.
- Build an original FINALBRO identity; use reference videos/screenshots for mechanics and layout, not copied assets or branding.
- Keep every gameplay and performance option documented and configurable.

## Target runtime
- Minecraft: 1.17.1
- Server: Purpur (1.17.1 build line)
- Java: 16
- No required custom JVM flags.

## Planned repository layout
- `server/` — baseline server properties and deployment notes.
- `config/purpur/` — reviewed Purpur configuration profile.
- `config/plugins/` — plugin configuration templates and explanations.
- `plugins/FINALBRO-FFA/` — custom Bukkit plugin source.
- `docs/` — gameplay specification, installation, compatibility and testing notes.

## Configuration policy
Configs will be based on the actual 1.17.1/Purpur options. Values that affect gameplay or plugin compatibility will not be changed blindly. Experimental options will be clearly marked and disabled by default until tested.

## Status
Initial repository setup. This is not yet a production-ready server pack. Each subsystem will be added, reviewed and tested in separate commits.
