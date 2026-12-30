# Gyroid Rush — Momentum Tag on a 3D Toroidal Gyroid

High-speed, Sonic-meets-skatepark multiplayer tag played on the surface of a triply periodic minimal surface (**gyroid**) wrapped into an edgeless **3-torus ($\mathbb{T}^3$)**. Built in strict vanilla Luau with Rokit, Rojo, Luau LSP, Selene, StyLua, and Lune.

See [`PLAN.md`](./PLAN.md) for the full mathematical, gameplay, and networking specification, and [`idea.md`](./idea.md) for the original concept notes.

## Gameplay Highlights

- **Manifold Surface Physics & Field-Directed Gravity:** Players adhere to $f(\mathbf{p}) = \sin u_x \cos u_y + \sin u_y \cos u_z + \sin u_z \cos u_x - c = 0$ with gimbal-lock-free parallel frame transport across floors, walls, and inverted loops. Jumping launches into open $f > 0$ space under continuous field gravity $\vec{g} = -g_0 \hat{\mathbf{n}}(\mathbf{p})$, letting players arc across tunnel spines onto adjacent branches.
- **Edgeless 3-Torus Arena ($\mathbb{T}^3$):** Coordinates wrap modulo $400$ studs across all 3 axes with a $3 \times 3 \times 3$ sliding `EditableMesh` chunk window and minimum-image toroidal unwrapping for coins, boost strips, remote players, and bots.
- **Coin Ribbons & Stealable Streak Jackpots:** Geodesic coin trails escalate a player's **Multiplier ($1.0\times \to 3.0\times$)** and top running speed while building a volatile **Streak Jackpot**. Getting tagged transfers `"It"`, steals 50% of the victim's active Jackpot, and launches the ex-Chaser with an **Escape Surge**.
- **Solo & Multiplayer Ready:** Matches automatically populate with geodesic-steering AI Runner/Chaser bots up to 6 participants and trim bots dynamically as human players join.
- **5 Rotating Round Mutators:** *Classic Gyroid*, *Cathedral Arches*, *Zero-Well Transfers*, *Living Manifold* (breathing level-set $c(t)$), and *Overdrive Coaster*.

## Controls

| Input | Action |
| ----- | ------ |
| `W A S D` / Left Stick | Run & carve along the local tangent plane |
| `Space` / `ButtonA` / Touch `JUMP` | Launch into 3D field-directed gravity flight |
| `Right-Click Drag` / `Shift` Toggle / `Q E` / Right Stick | Steer heading & orbit manifold camera |
| `M` / `NEXT MUTATOR [M]` (Studio / Solo) | Cycle immediately to the next round mutator |

## Standard Commands

| Script | Purpose |
| ------ | ------- |
| `.\scripts\check.ps1` | Run StyLua format check, Selene lint, Rojo sourcemap, and Luau LSP strict type analysis (`-Fix` to format, `-DownloadTypes` once to fetch Roblox types) |
| `.\scripts\test.ps1` | Run standalone headless Lune unit tests across all pure `src/shared/` modules |
| `.\scripts\build.ps1` | Generate `sourcemap.json` and build `build/game.rbxl` |
| `rojo serve` | Live-sync `src/` into Roblox Studio for playtesting |
| `.\scripts\publish.ps1 -ConfirmPublish` | Build and upload to Roblox Open Cloud (requires explicit user confirmation and Open Cloud env vars) |

## Repository Layout

```text
.
├── PLAN.md                         # Complete game design & technical architecture plan
├── AGENTS.md                       # Project coding standards & verification rules
├── src/
│   ├── shared/                     # Pure --!strict Luau (100% Lune-tested, no game:GetService)
│   │   ├── Vec3.luau               # Pure 3D vector, rotation & slerp math
│   │   ├── Types.luau              # Shared strict simulation & network types
│   │   ├── GyroidConfig.luau       # Tuning parameters & 5 mutator presets
│   │   ├── GyroidField.luau        # Torus wrapping, implicit gyroid field, gradient & Newton snap
│   │   ├── ParallelFrame.luau      # Gimbal-lock-free orthonormal tangent frame transport
│   │   ├── SurfaceController.luau  # Grounded carving, boost overdrive & field-gravity flight
│   │   ├── MarchingCubes.luau      # Watertight Kuhn tetrahedral isosurface mesh extractor
│   │   ├── TrackGenerator.luau     # Deterministic geodesic coin ribbons, boost strips & spawns
│   │   ├── MomentumRules.luau      # Streak multiplier, speed scaling, coin pickups & respawns
│   │   └── TagGameState.luau       # Match loop, tag LOS/steal resolution & geodesic bot AI
│   ├── server/
│   │   └── init.server.luau        # Authoritative match loop, motion envelope validation & snapshots
│   └── client/
│       ├── init.client.luau        # Responsive local simulation, prediction & input bindings
│       ├── GyroidRenderer.luau     # 3x3x3 sliding toroidal EditableMesh renderer & drop-shadow ring
│       ├── ManifoldCamera.luau     # Smoothed normal-aligned camera, field occlusion & speed FOV
│       ├── AvatarRig.luau          # Procedural banking hover-runner rig, trails & role halos
│       ├── TrackVisuals.luau       # Toroidally unwrapped coins, animated boost chevrons & SFX
│       ├── RemoteReplicator.luau   # Manifold-projected interpolation of remote players & bots
│       └── HudController.luau      # Speedometer, streak bar, 3D proximity radar & leaderboard
└── tests/
    ├── run.luau                    # Lune test suite runner
    ├── GyroidMath.spec.luau        # Torus seams, periodicity, finite-diff gradient & mesh winding
    ├── SurfaceController.spec.luau # Geodesic stability, toroidal wrap, field-gravity jumps & boosts
    ├── TrackAndStreak.spec.luau    # Deterministic ribbon placement & streak multiplier lifecycle
    ├── TagGameState.spec.luau      # Bot balancing, jackpot theft, solid-wall LOS & round transitions
    └── Mutators.spec.luau          # All 5 mutators, live Breathing surface adhesion & LowG/HyperSpeed
```

## Documentation & Releases

- **Player Guide:** [`COGNOTIK.md`](./COGNOTIK.md)
- **Repo & Toolchain Guide:** [`TOOLCHAIN.md`](./TOOLCHAIN.md) *(setup, `rojo serve`, Lune tests, `.rbxl` builds, and releasing)*
- **Latest `.rbxl` Release:** [GitHub Releases](https://github.com/SimiaCryptus/gyroid-rush/releases)
