# Configuration roadmap

## Baseline already committed
- `server/server.properties`: conservative 1.17.1 baseline.
- `view-distance=5` is the initial target, not a promise that every host can sustain 50 players.
- `spawn-protection=0` is intentional for an FFA arena.
- `online-mode=true` is the safe default. Only change proxy-related settings after the proxy topology and forwarding mode are explicitly decided.

## Next configuration groups
1. Purpur 1.17.1 settings — add only keys verified against the exact Purpur 1.17.1 build.
2. Bukkit/Spigot settings — tune entity activation, tracking and spawn limits without silently breaking farms or plugins.
3. World settings — define arena border, spawn, world rules, regeneration policy and cleanup boundaries.
4. Plugin settings — permissions, combat rules, kits, stats, menus, scoreboard/tab and optional integrations.
5. FINALBRO plugin — expose gameplay settings in a documented config with safe defaults.

## Validation rules
- Do not copy current-version config keys into a 1.17.1 server.
- Do not add made-up keys or assume a setting exists because another fork supports it.
- Keep gameplay-changing options separate from performance options.
- Mark risky or experimental options and leave them disabled until tested.
- Test each change on a disposable world before deploying it to the live server.
- No custom JVM flags are required by this project.

## Still undecided
- Exact Purpur build number.
- Arena dimensions, world border and spawn coordinates.
- Whether the server is standalone or behind the FinalBro Velocity proxy.
- Required third-party plugins and their exact versions.
- Target concurrent player count for the actual host.
