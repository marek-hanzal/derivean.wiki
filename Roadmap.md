# Roadmap

> **Live Source of Truth:** All active tasks, sub-issues, and blockers are tracked in **[GitHub Issues](https://github.com/marek-hanzal/derivean/issues)**. This page is a compact human-readable summary of the six planned phases.

---

## Phase 1 — Startup Flow, Live Globe, Disk Checkpoints & Planetary Cycles
**Epic:** [#1](https://github.com/marek-hanzal/derivean/issues/1) · *Foundation for deterministic time travel & interactive genesis*
- Restore pre-generation startup **Seed + Target Age** menu and retire live Day-Time speed-up (`1×` real time + discrete jumps only).
- **Live-evolving interactive 3D globe** during planet formation (fast L6 preview mesh, free rotation, **"Stop & Land Here"** at any committed step, and explicit click-to-land on the globe).
- Single-binary **statically compressed disk checkpoints** (`zstd`/`lz4`) on deterministic age anchors with bit-exact Golden Test (`0 → 500 Myr → save/load → 1 Gyr === 0 → 1 Gyr`).
- **Global `EventLedger`** (Deep-Time shocks + live Day-Time event radar), **core geodynamo/magnetosphere** (reversals & live Aurora), **Milankovitch cycles & Snowball Earth**, and density-driven **thermohaline overturning (AMOC)**.

## Phase 2 — Sub-Global Sphere-Native Cascade: Landforms, Coasts & Volcanism
**Epic:** [#2](https://github.com/marek-hanzal/derivean/issues/2) · *Blocked by [#1](https://github.com/marek-hanzal/derivean/issues/1)*
- Clean-slate **cubed-sphere quadtree cascade** (`Region → Local → Site`) with strict top-down apron independence, ~30 s high-fidelity landing compute, and **E-core background precomputation** to physical-field disk cache (never storing raw voxels).
- Sphere-native **mountains, fault scarps, glacial troughs/cirques, periglacial patterned ground, waterfalls, sandstone rock cities & natural arches** (Adršpach style), **desert dune regimes** (barchans, star dunes, yardangs), **complex impact craters**, **dam-break megafloods (`jökulhlaups`)**, **longshore drift** spits/lagoons, early-Earth giant tides, and calving glacier fronts.
- **Strictly terrain-coupled volcanism:** epoch-migrating stratovolcano chains, calderas, extensional **lava fissures**, ponded & convective **lava lakes**, **Surtseyan island birth**, and live Day-Time eruptions launching **real ballistic voxel/1/16 ejecta**.

## Phase 3 — Unified Stratified Deep Crust (`0 → ~16 km`), Caves, Materials & Ores
**Epic:** [#3](https://github.com/marek-hanzal/derivean/issues/3) · *Blocked by [#2](https://github.com/marek-hanzal/derivean/issues/2)*
- One unified **stratified-interval column (`0 → ~16 km` / magmatic solidus)** with in-simulation roof stability & collapse (zero noise carvers, zero cave-graph cheats).
- **Natural physical caves:** karst passages, drained basalt **lava tubes**, wave-cut sea caves, and subglacial tunnels.
- **128-entry material palette & zero-random P–T–X lithology:** activate all 51+ materials (`Marble`, `Quartzite`, `Slate`, `Schist`, `Gneiss`, `Hornfels`, `Obsidian`, `Gabbro`, etc.) derived strictly from composition, pressure, and temperature at zero extra voxel RAM.
- **Chemical geology & real metallogenesis:** natural shelf limestone, speleothems, travertine cascades, evaporite salt flats/domes, abyssal **black smokers**, mud volcanoes, acidic/$\text{CO}_2$ crater lakes, periodic **geysers**, physically placed ore deposits (`Fe` BIF, `Cu` porphyries, `Au/Ag` veins & **alluvial river placers**, `Sn/W/Li`, `Ni/Pt/Cr`, cratonic **kimberlite diamonds**), surface patinas, **Field Inspector rock biographies**, and finite Darcy **groundwater/springs**.

## Phase 4 — Live Day-Time Coupling: Oceans, Cryosphere, Weather, Optics & Audio
**Epic:** [#4](https://github.com/marek-hanzal/derivean/issues/4) · *Blocked by [#2](https://github.com/marek-hanzal/derivean/issues/2), [#3](https://github.com/marek-hanzal/derivean/issues/3)*
- **Open-ocean boundary forcing:** transoceanic **tsunamis** and live **astronomical tides** (including tide-gated sea caves & estuary tidal bores) conserving `VoxelWorld`'s finite water ledger.
- **Far-field plumes:** distant volcanic ash and transcontinental desert dust (`haboobs`) settling into `1/16` non-destructive cover.
- **Live cryosphere:** snow slab avalanches, glacier calving into drifting **icebergs**, spring river ice jams, and permafrost thaw (thermokarst).
- **Shared terrain-aware local 3D wind** driving coastal fog, eclipse wind, hurricanes, **tornadoes/waterspouts**, landslides/lahars, **quicksand/liquefaction**, limnic $\text{CO}_2$ overturns, **storm & volcanic lightning**, freezing rain/rime/hail, live bolides, and coseismic fault ruptures.
- **Physical optics & acoustics:** volumetric god rays, tinted haze, ice halos/moonbows/Brocken spectres, canyon colour bounce (GI), true load-driven water colour, **Blue Grotto** cave lighting, voxel-raycast cave/canyon reverb, and **singing dune sand**.

## Phase 5 — Evolving Flora (Trees to Grasses), Invisible Fauna & Skeletal Wind
**Epic:** [#5](https://github.com/marek-hanzal/derivean/issues/5) · *Blocked by [#2](https://github.com/marek-hanzal/derivean/issues/2), [#3](https://github.com/marek-hanzal/derivean/issues/3), [#4](https://github.com/marek-hanzal/derivean/issues/4)*
- **Threshold-driven abiogenesis** at seafloor black smokers (no hardcoded year), **4-resource physical economy** (light, water/fog, bedrock/ash/desert-dust minerals, N/humus), and **invisible marine & terrestrial fauna guilds** (BIF oxygenation, reef limestone, pollinators, dispersers, decomposers, herbivores).
- **Physics-bounded evolving plant genomes** across drifting continents (trees, shrubs, **grasses/meadows/steppes/reeds**, intertidal flora, succulents, mosses) generating **coal seams**, **Darwin's coral atolls**, and meandering **oxbow rivers**.
- **Procedural skeletal plants & grasses** (validated on benchmark genomes first, then full evolution from a single founder): clean procedural LODs, GPU cantilever wind bending, foliage-specific audio, CPU/Jolt fracture on storms/avalanches/**player cuts**, and seed planting.
- **Living Day-Time biosphere:** seasons, succession, **Yellowstone thermophilic rings**, pink salt lakes, watermelon snow, **bioluminescent surf**, *foxfire* fungi & **Waitomo** cave ceilings, and $\text{O}_2$-gated **wildfires / pyrocumulonimbus**.

## Phase 6 — Future Gameplay: Grid-Aligned Building, Crafting, Mechanics & Electricity
**Epic:** [#6](https://github.com/marek-hanzal/derivean/issues/6) · *Blocked by [#3](https://github.com/marek-hanzal/derivean/issues/3), [#4](https://github.com/marek-hanzal/derivean/issues/4), [#5](https://github.com/marek-hanzal/derivean/issues/5)*
- **Dual modes on one core:** Planetary Simulator / Sandbox + Pioneer / Survival / Engineering mode.
- **Strict grid-aligned voxel aesthetic** (`1 m` / `1/8 m` / `1/16` cover + sparse fine `1/16` micro-voxel detail): dynamic 6-DOF Jolt motion & shattering while falling/moving, cleanly **re-voxelizing back onto the aligned grid** once settled or built.
- **Universal `StructuralGraph` on the grid:** bridges, castles, cities, notched log cabins, and shored mines with real elastic flexing, wood creaking, and overload fracture.
- **In-world physical crafting & metallurgy:** upstream ore prospecting, drained/shored mines, fire-setting, genome timber, ceramic kilns, charcoal/coal smelting furnaces pouring molten metal into molds, bronze/steel alloys & glass.
- **Mechanical power, transport & real electricity:** irrigation canals, dams, water wheels, windmills, steam/geothermal engines, boats, cableways, **iron railways + Jolt minecarts**, and a real **Ohm/Kirchhoff nodal electricity solver** (with Joule heating melting overloaded thin wires).
