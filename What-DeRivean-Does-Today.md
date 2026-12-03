# What DeRivean Does Today

Snapshot of the core capabilities currently built on the `sphere-first` physical geology engine.

---

## Planetary Deep-Time Simulation (`@simulation`, `0 → 12.2 Gyr`)
- **Thermal & Stellar Evolution:** 4-isotope Bulk Silicate Earth radiogenic decay + CMB cooling, solar luminosity evolution from faint young Sun through red-giant surface remelting (`12.2 Gyr`), magma-ocean $\text{H}_2\text{O}$/$\text{CO}_2$ equilibrium, IAPWS ocean condensation, and moist-greenhouse hydrogen escape.
- **Continuum Viscoplastic Plate Tectonics:** Spherical P1 finite-element mobile-lid membrane solver (`LidMomentum` + geometric multigrid `LidMultigrid` + NEON/AVX2 SpMV kernels), differential oceanic/cratonic basal drag, unified fault damage, isopycnic cratonic keels, CICSAM sharp continent–ocean margins, subduction with slab-pull & MASH/TTG crust differentiation, and elastic lithospheric flexure (`D∇⁴w`).
- **Hydrosphere, Carbon & Climate:** Finite global water and abiotic carbon ledgers, Fill–Spill–Merge marine & freshwater basins, global Priority-Flood river networks + stream-power incision (`SphereLandform` at `~28 km`), wind-driven ocean currents/upwelling, coastal wave quarrying, and deep-time impact cratering.
- **Global Atmosphere & Disasters:** Spectral `T42` baroclinic circulation (`SpectralAir`), Lagrangian hurricanes (Emanuel WISHE), extratropical cyclones, supercells, transoceanic `Tsunami` routing, global `VolcanicAsh` plume transport, and live `VolcanicFlow` lava/pyroclastic emplacement (`96 m` local tangent grid).

## Real-Time Voxel Physics (`@engine`)
- **Voxel World & Granular Matter:** Sparse `4 m` cubic chunks (`1 m` tiles of `8 × 8 × 8` voxels at `12.5 cm`), non-destructive `1/16` fine surface cover (`7.8125 mm`) with `1/16` pore moisture, Jolt rigid-body physics & structural support/collapse checks, floating-origin ENU recentering anywhere on the sphere.
- **Live Fluids & Thermal Lava:** Finite `30 Hz` voxel water with `1/16` wave solver, 3D breaking crests, foam, and Shields sediment erosion; `8 Hz` cellular `ViscousLava` with 6-bit per-voxel blackbody temperature, radiative/conductive cooling, crusting, and Bingham viscous slumping.

## Native Hardware Rendering, Audio & Shell (`@render`, `@audio`, `@app`)
- **Renderer (`SDL_GPU` + `Slang`):** Packed 4-word terrain, 4-cascade curved shadows, atmospheric sky dome, 9,096 BSC5 stars & 8K Milky Way, 3D volumetric clouds, valley fog & rainbows, directional ocean swells, blackbody lava bloom, AgX tonemapping, and interactive 3D orbital globe.
- **Physical Audio (`SDL3` + embedded CC0 Opus):** Lock-free mixer, ISO 9613-1 air absorption, speed-of-sound thunder propagation, procedural wind/dust synthesis, and underwater low-pass filtering.
- **Desktop Shell (`SDL3` + `RmlUi`):** Embedded HUD, Field Inspector (`I`), 3D globe map (`M`), live loading progress & cancellation, and zero external runtime libraries or asset files.
