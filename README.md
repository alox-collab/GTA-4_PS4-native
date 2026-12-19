# GTA IV — Native PS4 Performance & Quality Project

**Native GTA IV research and engineering for PlayStation 4 (Orbis), built on LibertyRecomp / Graine-ReXGlue.**

> **Performance direction:** make the native PS4 build measurably faster and more stable, first pursuing a consistent **30 FPS** in representative gameplay. **60 FPS is a stretch research target**, not a promised result or an assumed capability of PS4 Fat.

This repository is the implementation and engineering home for the PS4 port. It combines the native source tree, PS4-specific build/package tooling, renderer work, profiling instrumentation, and console validation notes. The separate [field-testing repository](https://github.com/alox-collab/learning-gta4-ps4) remains the home for raw test observations and independently recorded console evidence.

## Project description

The objective is to improve frame time, frame pacing, stability, audio continuity, visual correctness, and controller integration on real PS4 hardware. The project prioritizes native execution and reproducible evidence. It does not depend on Wine, OrbisDesk, remote rendering, or an external compatibility layer.

This is an engineering project, not a claim that a particular frame rate has already been achieved. Every optimization must be tied to a source revision, exact build, matching symbols, controlled test conditions, and an actual console result before it is called successful.

## Current status

- **Active investigation — 2026-12-20:** a source-level inventory of all 89 generated recompilation shards found per-shard `REX_STORE_U32` macro overrides in 87 shards. This refines the earlier header-only Store Guard audit; see the updated [generated-store guard audit](docs/RECOMPILER_STORE_GUARD_AUDIT.md). The finding is not yet a measured runtime cost or FPS result, and no executable source has been changed.
- Native PS4 target and packaging workflow exist.
- The PS4 build uses the Graine/ReXGlue application with the Orbis RADV/Vulkan bundle.
- The PS4 target is compiled for AMD Jaguar (btver2); the platform-specific build instructions and toolchain checks are in [ps4/BUILD.md](ps4/BUILD.md).
- A GitHub Actions workflow builds the PS4 EBOOT and a game-free package using pinned external toolchain inputs: [ps4.yml](.github/workflows/ps4.yml).
- The repository contains console handoff notes, profiling results, renderer investigation notes, and package safety rules.
- Earlier console reports describe roughly 15–20 FPS in demanding scenes, but this is historical, scene-dependent evidence—not a newly measured universal baseline.
- Previous profiling found substantial CPU work in both the game render/handoff path and the Vulkan recorder. A renderer rework proposal estimated possible gains, but the high-risk work packages were not implemented or validated as a complete prototype.
- **Active investigation (2026-12-20):** a source-level scan classified the `REX_STORE_U32` overrides in all 89 generated shards: 87 were classified as unconditional, one under `REX_PS4_STORE_GUARD`, and one under `REX_PS4_GUEST_MEMORY_TRACE`. This is a source finding—not proof of emitted machine instructions or runtime cost. See [the generated-shard audit](docs/GENERATED_STORE_MACRO_SHARD_AUDIT.md).

**Current measured facts, estimates, and open hypotheses are deliberately separated.** See [the evidence register](docs/RESEARCH_REGISTER.md).

## Performance targets

| Target | Meaning | Acceptance rule |
|---|---|---|
| Baseline | Reproduce the current build and console behaviour | Same hardware, save, route, build identity and repeatable capture |
| 30 FPS | Primary performance objective | Sustained frame pacing in agreed gameplay scenes, not a brief peak |
| 60 FPS | Stretch research objective | Consider only after 30 FPS stability and a measured frame-time budget make it plausible |

At 30 FPS the frame budget is 33.33 ms; at 60 FPS it is 16.67 ms. The CPU-side work, GPU work, synchronization, streaming, and audio must all fit the budget. A frame counter alone is insufficient: long-frame frequency and frame-time distribution matter.

## What we are optimizing

1. **Recompiler and generated guest code:** guest memory access, register/state synchronization, call overhead, generated code size and instruction selection.
2. **Game render-thread handoff:** per-command validation/copying, locks, staging, command publication and diagnostic work on hot paths.
3. **Vulkan recorder and RADV interaction:** command generation, pipeline/descriptor/texture preparation, state binding, submission and redundant work.
4. **Memory and asset streaming:** allocation churn, cache behaviour, resource lifetime, decompression and stalls.
5. **Audio scheduling:** mixer/XMA workload, wake-up latency and underruns without sacrificing frame time.
6. **Frame pacing and synchronization:** wait time, thread placement experiments, queue depth and long frames.
7. **Visual quality and input:** renderer correctness, resolution/scaling, shadows, effects, DualShock 4 support and other platform features—only after performance/stability budgets are understood.

**Important:** reducing translation/recompiler overhead may help, but available profiles do not support treating it as the only bottleneck. The project has identified large costs in per-draw handoff and Vulkan recording as well. Optimization must follow current profiles, not a single assumed cause.

## Start here

- [Project roadmap](docs/PROJECT_ROADMAP.md) — staged goals, priorities and stop/go gates.
- [Research register](docs/RESEARCH_REGISTER.md) — what is measured, estimated, unverified or rejected.
- [Recompiler and CPU analysis](docs/RECOMPILER_CPU_ANALYSIS.md) — guest-code translation versus runtime execution costs.
- [PS4 generated-store guard audit](docs/RECOMPILER_STORE_GUARD_AUDIT.md) — header-level store-guard gating and historical evidence.
- [Generated-shard macro audit](docs/GENERATED_STORE_MACRO_SHARD_AUDIT.md) — 89-shard source classification and the next verification steps.
- [Benchmark protocol](docs/BENCHMARK_PROTOCOL.md) — controlled console testing and evidence requirements.
- [PS4 diagnostics and trace guide](docs/PS4_DIAGNOSTICS_AND_TRACE.md) — hitch/hang watchers, thread sampling, output channels and open verification items.
- [Reference repositories](docs/REFERENCE_REPOSITORIES.md) — how upstream and related projects are used.
- [PS4 build instructions](ps4/BUILD.md) — supported clean build.
- [PS4 handoff](ps4/HANDOFF-2026-11-02.md) — dated console/build history; read the latest dated entry first.
- [Renderer rework scope and results](ps4/RENDERER-REWORK-SCOPE.md) — historical profiling, estimates and why the proposed rework was stopped.
- [Controller feature notes](docs/SONY_CONTROLLER_FEATURES.md) — current SDL-based controller feature boundaries.

## Build and package safety

Read [AGENTS.md](AGENTS.md), [ps4/BUILD.md](ps4/BUILD.md), and [ps4/package/README.md](ps4/package/README.md) before building or packaging.

- The console package must contain the Orbis EBOOT produced by `create-fself`, never the host x86-64 ELF.
- Validate that the staged EBOOT matches the generated Orbis EBOOT before packaging.
- Run the package validator and inspect the GP4 manifest.
- Keep Xbox 360 game data outside Git and outside the distributable PKG. The game data is user-supplied and installed locally on the console.
- Preserve SDK/toolchain fingerprint checks. Do not silently substitute unpinned SDK files or stubs.
- A successful CI build is not proof of boot, gameplay, frame rate, or stability on a physical console.

## Development rules

- Measure first; change one variable at a time.
- Keep every experiment isolated and reversible.
- Match every profile to the exact ELF/EBOOT that generated it.
- Report median and spread across repeated runs; do not compare unrelated scenes or different hardware as if they were controlled.
- Keep profiling-enabled runs separate from normal performance runs.
- Do not merge optimizations that trade away correct rendering, audio, input, or crash stability for a transient FPS spike.
- Preserve generated-source and submodule provenance; document any upstream cherry-pick or local patch.
- Do not commit proprietary game files, console identifiers, private logs, credentials, or personal data.

## Reference projects

- [LibertyRecomp](https://github.com/OZORDI/LibertyRecomp) — original recompilation framework.
- [plastikman/gta4-ps4](https://github.com/plastikman/gta4-ps4) — historical PS4 implementation and experiments.
- [elripalda/gta4-ps5](https://github.com/elripalda/gta4-ps5) — PS5 implementation; useful for ideas, not a drop-in PS4 solution.
- [learning-gta4-ps4](https://github.com/alox-collab/learning-gta4-ps4) — field testing and console observations.

See [docs/REFERENCE_REPOSITORIES.md](docs/REFERENCE_REPOSITORIES.md) for portability and licensing rules.

## Legal and distribution

This project is unofficial and is not affiliated with Rockstar Games or Sony. The presence of GPL-licensed framework code does not grant rights to redistribute proprietary GTA IV assets, game data, executables, keys, or user saves. Review the applicable license and notices before redistributing source changes. Distribute only material that the project has the right to publish.

---

**Guiding principle:** identify the limiting stage, quantify it, change one thing, rebuild, test on the target hardware, and publish the result—including negative results.
