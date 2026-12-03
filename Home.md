# DeRivean

**DeRivean** is a desktop **material-first voxel physics sandbox** simulating an entire Earth-like planet from its molten formation (`0 yr`) through deep geological time (`4.6 Ga` and up to red-giant remelting at `12.2 Ga`) down to real-time `12.5 cm` voxel exploration and world-shaping.

> **Note on source of truth:** This Wiki is a **human-facing overview mirror**. Live roadmap tasks, Epics, and blockers live exclusively in **[GitHub Issues](https://github.com/marek-hanzal/derivean/issues)**, and authoritative technical contracts & scientific citations live in **`docs/`** inside the repository.

---

## Core Idea
Most voxel games paint terrain with procedural noise and fake water, lava, and weather in shaders. DeRivean treats **matter, physics, chemistry, and environment as the single source of truth**:

- **Every ocean, mountain range, volcanic cone, cave, ore vein, and plant** emerges from simulated physical and chemical conservation laws — never from random placement or shader cheats.
- **Single self-contained native binary:** Pure C++20 across five modules (`@simulation`, `@engine`, `@render`, `@audio`, `@app`), statically linking all libraries (`SDL3`, `RmlUi`, `Jolt`, `FreeType`, `libwebp`, `libopus`, `core-math`), compiling `Slang` shaders at build time, and embedding every asset directly into binary memory (`DeRivean.app` on macOS arm64, `DeRivean.exe` on Windows x64).

---

## Where to Go Next
- **[[What DeRivean Does Today|What-DeRivean-Does-Today]]** — Current planetary, voxel, weather, rendering, and audio capabilities.
- **[[Roadmap]]** — Compact overview of Phases 1–6 (from interactive genesis globe and mountains/caves/volcanism to evolving skeletal flora and grid-aligned engineering) linked directly to GitHub Epics.
- **[[Design Principles|Design-Principles]]** — Deep-Time vs. Day-Time regimes, module boundaries, and core invariants.
