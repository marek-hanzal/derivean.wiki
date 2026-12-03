# Design Principles & Architecture Overview

A high-level guide to how DeRivean is organized. Authoritative technical contracts live in [`docs/architecture.md`](https://github.com/marek-hanzal/derivean/blob/main/docs/architecture.md) and [`AGENTS.md`](https://github.com/marek-hanzal/derivean/blob/main/AGENTS.md).

---

## Five Independently Owned C++20 Modules
| Module | Responsibility |
| --- | --- |
| **`@simulation`** | Deterministic planet (`0 → 12.2 Gyr`), tectonics, climate, hydrology, volcanism, strata, ecology, and material definitions. |
| **`@engine`** | Authoritative playable world: voxel streaming, Jolt physics & collapse, finite water/waves, thermal lava, granular cover, and gameplay state. |
| **`@render`** | Native `SDL_GPU` + build-time compiled `Slang` shaders: terrain, shadows, sky/stars, volumetric clouds, water/cave optics, and 3D orbital globe. |
| **`@audio`** | Physical & procedural audio (`SDL3` + embedded CC0 `.opus`): lock-free mixer, air absorption, geometric reverb, and material process synthesis. |
| **`@app`** | Native desktop shell (`SDL3` + `RmlUi`): window, input, HUD/menus, world loader, and single-binary packaging. |

---

## Core Design Invariants
1. **Deep-Time vs. Day-Time (No Live Speed-Up):** Deep-Time evolves over fixed deterministic committed steps; Day-Time runs strictly at `1×` real time for exact physics substeps, using discrete jumps for time travel.
2. **Exact Time & Order Determinism:** `0 → 500 Myr → 1 Gyr` produces the exact same geological state as jumping straight `0 → 1 Gyr`; sub-global tiles are top-down deterministic and independent of player teleport order.
3. **Persist Physical Fields, Never Raw Voxels:** Disk caches store versioned, compressed physical state (`SpherePlanet` checkpoints and regional stratified fields); voxels materialize on demand around the player.
4. **Sphere-Native Clean-Slate Physics:** All sub-global terrain, volcanism, cave, and hydrology solvers are written natively on the sphere against cited scientific literature (no legacy flat-tile ports).
5. **Physical Active-Set Gating:** Subsystems activate and skip work strictly from physical/chemical state (`lithosphereM`, `surfaceWater`, `ice`, abiogenesis thresholds, `biomass`) — never hardcoded epoch years.
6. **Global Fields → Local Voxel Materialization:** Planetary phenomena (tsunamis, tides, distant volcanic ash, desert dust, storms) propagate globally as lightweight fields and materialize into authoritative voxels inside the player's active zone.
7. **Material-First Conservation & Strict Grid Alignment:** All static built and settled matter snaps cleanly to the aligned voxel/sub-voxel grid (`1 m` / `1/8 m` / `1/16`), while moving/falling/flexing bodies use continuous Jolt and elastic physics.
