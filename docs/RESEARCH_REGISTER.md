# Research and evidence register

This document separates measured observations from estimates and hypotheses. Historical measurements are tied to their original build and test conditions; they are not automatically the current baseline.

## Current repository facts

| Item | Status | Evidence location |
|---|---|---|
| Native PS4 build target exists | Confirmed in source/docs | `ps4/CMakeLists.txt`, `ps4/BUILD.md` |
| PS4 target uses AMD Jaguar `btver2` and disables AVX | Confirmed in build configuration | `ps4/CMakeLists.txt` |
| PS4 target uses Graine/ReXGlue and Vulkan/RADV | Confirmed in build configuration | `ps4/CMakeLists.txt`, `.github/workflows/ps4.yml` |
| CI downloads pinned SDK, DXC, OpenSSL and builds module stubs | Confirmed in workflow | `.github/workflows/ps4.yml` |
| Package safety requires Orbis EBOOT, not host ELF | Confirmed project rule | `AGENTS.md`, `ps4/BUILD.md` |
| Xbox 360 game data must remain outside the package | Confirmed project rule | `AGENTS.md`, `ps4/BUILD.md` |
| Controller feature documentation exists | Confirmed | `docs/SONY_CONTROLLER_FEATURES.md` |
| PS4 hitch watcher checks for a missing present for at least 300 ms after 900 presents, with a 20 s sampling cooldown | Confirmed in inspected source | `Ps5HitchWatch()` in `windowed_app_main_sdl.cpp`; see [diagnostics guide](PS4_DIAGNOSTICS_AND_TRACE.md) |
| PS4 hang monitor checks registered waits and can request up to two thread snapshots at nominal 30 s / 60 s no-present ticks | Confirmed in inspected source | `Ps5DiagMonitor()` in `windowed_app_main_sdl.cpp`; see [diagnostics guide](PS4_DIAGNOSTICS_AND_TRACE.md) |
| Direct guest-trace writers use `/data/LibertyRecomp/logs/gta4-guest-trace.txt` | Confirmed for inspected direct-write call sites only | `memory_ps4.cpp`, selected `graphics_system.cpp` paths |
| `SampleAllThreads()` conditionally forwards text to `g_trace_sink` | Confirmed; pointer starts null, setter exists, but no setter caller appeared in the recursive search of `glue/rexglue-sdk-main/src`; full-repository registration remains unresolved | `ps5_diag.cpp`; search scope and destination must be verified |
| Repository PS4 config sets `ps4_cpu_sampler = false` | Confirmed as a file value; effective console override unverified | `ps4/configs/native.toml` |


## PS4 diagnostics interpretation

The hitch watcher, prolonged-hang monitor, periodic CPU sampler and detailed native renderer profiler are separate mechanisms. They have different triggers, overheads and output paths. A thread snapshot is not a continuous profile, an FPS counter is not a CPU profile, and a profiling-enabled run is not directly comparable to a normal gameplay run.

The direct guest-trace path is distinct from the historical general REX log directory. The conditional `g_trace_sink` destination has not yet been verified, so do not claim that every `SampleAllThreads()` line is present in the guest trace. See [PS4 diagnostics and trace guide](PS4_DIAGNOSTICS_AND_TRACE.md) for trigger conditions, path distinctions and unresolved checks.

## Historical console/profile observations

The dated PS4 handoff and renderer-rework documents describe prior console runs and symbolized profiles. Treat them as historical engineering evidence and always check the exact build identifier before reusing a result.

- Earlier field reports describe approximately 15–20 FPS in demanding scenes. Scene complexity, configuration and capture method affect the result.
- A 720p experiment was reported with no meaningful FPS change in that test, suggesting that reducing pixel workload alone did not remove the limiting CPU work. This does not prove that the GPU is never limiting.
- Historical profiles identified substantial costs in the render-thread/handoff path and the Vulkan recorder.
- The renderer scope note reports recorder time around 40–50 ms in a demanding capture and render-thread game/handoff work in the same general range. These are capture-specific observations, not universal constants.
- The renderer note reports that faster `memcmp` and spin-lock changes did not produce an FPS improvement in the tested runs. Spin locks reduced some lock overhead but shifted more waiting onto the recorder.
- A previous renderer-rework plan estimated that more invasive worker preparation and state-command elimination might move some runs toward roughly 27–30 FPS. The note says this was an estimate from profile shares; the full prototype was not implemented or validated. Do not advertise this as an achieved result.
- Historical console handoff notes report a clean package that installed and loaded into gameplay. Re-run the current build and package before treating that as current release validation.

## Translation / recompiler question

The phrase "translation cost" can refer to several different things:
1. Offline/static recompilation or code generation.
2. Runtime dispatch and guest-to-host helper calls.
3. Execution cost of generated host code.
4. Guest memory access helpers, register synchronization and ABI glue.

These are not interchangeable. The project is based on static recompilation; it is unsafe to assume that the dominant runtime cost is repeatedly translating guest instructions. Historical profile notes describe memory access and arithmetic in generated guest code, alongside renderer handoff and recorder work. A profile must attribute time to each category before prioritizing it.

## Generated guest-code evidence update

A local UCRT64 source inventory collected at checkout `6752338` reported 182,634 textual `REX_STORE_U32(` occurrences across generated shards. This is not a dynamic store count and must not be used as a per-frame frequency estimate. The current generated header gates the two-range PS4 store guard behind `REX_PS4_STORE_GUARD`; the normal macro branch in that header does not contain those two range comparisons. However, a subsequent local scan found shard-local `REX_STORE_U32` overrides in all 89 generated shards. 87 were classified as unconditional by the scan, one as store-guard conditional, and one as guest-memory-trace conditional. The shard-local result means the header-only observation is incomplete for determining the effective macro in each translation unit.

The shard scan tracks conditional nesting but does not fully evaluate every preprocessor expression. It does not prove the exact active macro after preprocessing, emitted machine instructions, dynamic execution frequency, or CPU cost. See [the generated-shard macro audit](GENERATED_STORE_MACRO_SHARD_AUDIT.md) for representative patterns and the verification plan. Do not remove the overrides or range checks before confirming the generator source, exact compile commands, optimized assembly, and protected-write semantics.

The historical handoff also records a line-level classification of hot guest-code samples: memory access ~36%, arithmetic 23%, compare/branch 9%, calls 9%, stack 5%, call-site register synchronization ~7%, and LR 2.6%. This was derived from debug-line objects in a historical run and is not a current whole-frame profile. See [recompiler CPU analysis](RECOMPILER_CPU_ANALYSIS.md) and [the store-guard audit](RECOMPILER_STORE_GUARD_AUDIT.md).

### 2026-12-20 generated-shard macro follow-up

A separate Jupyter/Python scan classified all 89 `gta4_recomp.*.cpp` shards by the preprocessor context around their `REX_STORE_U32` override:

- 87 shard overrides were classified as unconditional by the scan's tracked preprocessor nesting.
- One override (shard 2) was under `REX_PS4_STORE_GUARD`.
- One override (shard 70) was under `REX_PLATFORM_PS4 && REX_PS4_GUEST_MEMORY_TRACE`.
- Each shard's relevant macro body contained the textual `0x8285e000u` range expression.

This reveals a source-level override layer not captured by inspecting `gta4_init.h` alone. It does **not** establish that all 87 overrides are active in the PS4 build, that their checks survive compiler optimization, that the in-range calls execute during gameplay, or that they materially affect frame time. The scan's conditional parser is approximate and does not fully evaluate `#elif` expressions or compiler definitions. The generator/template or patch step that produced these shard-level overrides has not yet been located. See [the updated store-guard audit](RECOMPILER_STORE_GUARD_AUDIT.md).

## Hypotheses requiring fresh measurement

| Hypothesis | Why investigate | Required evidence |
|---|---|---|
| Generated guest code spends significant time in memory helpers | Jaguar CPU and historical code-profile notes | Matched ELF profile, per-function samples and memory helper attribution |
| Per-command handoff is a major frame cost | Historical capture-split measurements | Current same-build capture with command counts and handoff timers |
| Recorder preparation can move to worker | Worker historically had spare capacity in one capture | Queue/wait timeline, worker saturation, data lifetime and ordering proof |
| Redundant state commands can be removed | Many state commands were observed per frame in historical scope note | Equivalence proof against device state, render tests and command counts |
| ThinLTO may improve generated/native code | General compiler possibility | Toolchain support, link resource use, binary correctness and console A/B test |
| Memory/streaming stalls affect frame pacing | GTA IV asset workload | Allocation/streaming telemetry and correlated long-frame traces |
| 60 FPS is feasible on PS4 Fat | User's stretch goal | End-to-end frame budget at 16.67 ms in demanding scenes |

## Rejected or inconclusive directions

- Lowering resolution alone did not materially improve FPS in one historical test; repeat only if GPU evidence changes.
- Increasing CPU core count/using the seventh core did not materially improve the cited historical test.
- Faster memory comparison did not improve FPS in the cited test because the worker was not the pacing limit.
- Spin locks reduced lock cost but did not improve FPS in the cited test.
- Audio scheduling changes can trade audio continuity against CPU time available to rendering; evaluate independently.
- Do not repeat these experiments without a new hypothesis, a changed workload, or new measurements.

## Evidence labels

Use these labels in issues and reports:
- **Measured:** captured on identified hardware with exact build/config and repeatable procedure.
- **Observed once:** real observation, but insufficient repetitions or controls.
- **Profile-derived:** inferred from matched symbols and a recorded profile.
- **Estimated:** arithmetic or extrapolation from profile shares; not a runtime result.
- **Hypothesis:** plausible explanation awaiting measurement.
- **Unverified port:** code or result from another platform/branch not yet tested on PS4.
- **Rejected in tested conditions:** no benefit or regression in a specified experiment; not a universal proof.

## Required citation inside project reports

Every performance claim should include the source commit, build ID, EBOOT hash, matching ELF hash, console model, firmware/runtime, config hash, scene, run count, capture mode and raw log/profile location. If any of these are missing, downgrade the claim's evidence label.
