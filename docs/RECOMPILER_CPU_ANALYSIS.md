# Recompiler and CPU performance analysis

## Why "reduce translation cost" is not a complete optimization plan

LibertyRecomp uses static recompilation: guest PowerPC code is transformed into host-side code ahead of normal gameplay. Runtime performance can still be limited by generated code and runtime support, but that is different from continuously translating every guest instruction while the game runs.

For this project, distinguish:

- **Generation/build time:** source generation, C++ compilation, linking and executable size. These affect developer iteration and build resources, not directly the steady-state frame time once the game is running.
- **Runtime dispatch:** entry points, indirect calls, guest function boundaries and host glue.
- **Generated guest execution:** the actual host instructions corresponding to GTA IV's guest code.
- **Guest memory access:** address translation, bounds checks, endian conversion, unaligned access handling and helper calls.
- **Register/ABI synchronization:** save/restore or materialization of guest registers around calls.
- **Renderer handoff:** game-side commands crossing into the native renderer.
- **Vulkan recording/driver work:** native CPU work after the game has prepared a draw.

The optimization priority must come from a profile of the running console build. A smaller generated binary or faster build does not automatically mean a faster frame.

## CPU pipeline to measure

| Stage | Example work | Useful measurements |
|---|---|---|
| Game logic / recompiled guest code | physics, AI, world updates, scripting | thread samples, hot functions, guest instruction/call counts |
| Guest memory helpers | loads/stores, address mapping, endian conversion | helper samples, access-size distribution, cache/miss evidence if available |
| Recompiler glue | dispatch, call wrappers, register state | calls/frame, wrapper time, generated code size |
| Render thread | draw preparation and state capture | time/frame, draws/frame, commands/frame |
| Handoff | validate/copy, lock, stage, publish | time/frame, lock wait, queue depth, commands per draw |
| Worker | prepare pipelines, descriptors, textures, constants | busy time, queue wait, preparation cost |
| Recorder | Vulkan command emission, state binding, submit | time/frame, per-command/draw time, submit cost |
| GPU | actual execution and presentation | GPU timestamps/utilization and wait reasons where available |

## Practical investigation order

1. Capture the normal workload with diagnostics minimized.
2. Capture a separate profiling workload with sampling/timers enabled.
3. Match the profile to the exact EBOOT and unstripped ELF from that run.
4. Identify the top functions and classify them into the stages above.
5. Check whether a hotspot is on the critical path or merely consumes spare parallel capacity.
6. Estimate the maximum possible frame-time reduction if the hotspot were removed.
7. Change one item, rebuild, and repeat the same console route.

A function using many CPU cycles is not automatically frame-limiting. For example, speeding a worker that has spare capacity may not change frame time if the render thread or recorder still sets the pace.

## Candidate optimization families

### Generated guest code
- Inspect hot generated functions and their corresponding guest addresses.
- Quantify memory helper and register synchronization cost.
- Check whether compiler optimization is inhibited by aliasing, opaque calls or conservative barriers.
- Preserve guest-visible memory ordering, exception behaviour and exact integer/floating-point semantics.
- Do not remove register synchronization based only on assumptions about the PowerPC ABI; validate volatile/nonvolatile register rules and call boundaries.

### Memory access
- Audit common aligned and unaligned read/write paths.
- Specialize only frequent access widths and proven address classes.
- Avoid undefined behaviour, invalid pointer aliasing, host out-of-bounds access and endian mistakes.
- Use correctness tests across randomized addresses, sizes and boundary conditions before console profiling.

### Compiler and LTO
- Treat `-O`, target CPU flags and ThinLTO as independent experiments.
- Confirm Clang/LLD and all static libraries support the selected LTO mode.
- Record peak link memory, link time, executable size and section layout.
- Verify generated Orbis EBOOT, package validation and actual boot before measuring gameplay.
- Never enable a proposed flag globally without checking whether it also affects host tools or incompatible targets.

### Render/recorder
- Do not classify renderer overhead as "translation". It is downstream CPU work and may dominate even if generated guest code is optimized.
- See [renderer rework scope](../ps4/RENDERER-REWORK-SCOPE.md) for historical profile data and the explicit reasons high-risk rework was not pursued.

## PS4 generated-store guard audit

The source inventory and the current macro definition must be read together. A local UCRT64 inventory collected at the pre-sync checkout (`6752338`) reported 182,634 textual `REX_STORE_U32(` matches across generated shards. This is a source-occurrence count only: it is not the number of stores executed per frame, the dynamic frequency of any address range, or proof of a measurable runtime cost. The reported highest-count shards were `gta4_recomp.87.cpp` (4,572), `.57.cpp` (3,579), and `.88.cpp` (3,461).

At the current repository source revision, `generated/gta4_init.h` places the PS4 executable-page store guard behind:

```cpp
#if REX_PLATFORM_PS4 && defined(REX_PS4_STORE_GUARD)
```

When that condition is false, the normal `REX_STORE_U8/U16/U32/U64` definitions perform the direct volatile store with the normal guest-address trace hook and endian conversion. Therefore, the two protected-range comparisons are not unconditionally paid by every guest store in the default macro branch. The effective compile definition must still be verified against the exact PS4 build command or compile database before attributing this to a particular EBOOT. The reviewed PS4 CMake configuration did not show an explicit definition of `REX_PS4_STORE_GUARD`; this source review alone is not a substitute for checking the actual compile command.

The guard covers the ranges `0x8285e000–0x82860000` and `0x82513000–0x82514000`. It is a safety mechanism for writes into executable/read-only guest pages, not a general guest-memory translation helper. Do not remove or bypass it without proving the active build mode and preserving the intended fault behaviour.

A separate set of PS4-only explicit address checks and `GTA4_Ps4GuestStoreTrace()` calls is present in the inspected generated function `sub_8217B3C8` in `gta4_recomp.2.cpp`. Those call-site checks are distinct from the optional macro guard. Their total count and dynamic hotness have not been established by the current inventory; inspect them separately and account for the effective trace setting.

Historical handoff evidence records that the guard did not fire during the XCVIII gameplay test and that XCIX changed the generated store macros to make the guard opt-in. The same note records a `.text` size change from 73.27 MB to 69.12 MB; it does not establish a corresponding FPS improvement. Treat these as historical build observations, not current-build performance measurements. See [the dedicated audit](RECOMPILER_STORE_GUARD_AUDIT.md).

## Historical guest-code sample breakdown

The dated PS4 handoff records a line-level classification of hot recompiled guest-code samples: memory access about 36%, arithmetic 23%, compare/branch 9%, calls 9%, stack 5%, call-site register synchronization about 7% (mostly XER and CR6 save/restore), and LR 2.6%. The note describes this as a scratchpad analysis of debug-line objects covering about 60% of render-thread guest samples. These percentages describe that historical sample classification, not total frame time, all CPU time, or a current matched profile. They are useful for choosing what to profile next, not for claiming a current bottleneck.

## Performance arithmetic

At 30 FPS, the end-to-end frame budget is 33.33 ms. At 60 FPS it is 16.67 ms. If two critical CPU stages each require tens of milliseconds and run in a pipeline, reducing only one may simply move the bottleneck to the other. The critical-path timeline—not the sum of all thread CPU time—determines throughput.

For every proposed optimization, calculate:
- measured time currently spent in the target stage;
- portion that is actually removable;
- synchronization or queue wait added elsewhere;
- new bottleneck after the change;
- expected frame-time distribution, not just best-case FPS.

## Required result format

Report the hotspot, sample percentage and absolute time; exact ELF/build identity; scene and draw count; whether it is critical-path work; before/after frame-time percentiles; and correctness/stability results. If the exact ELF is unavailable, do not publish function-level attribution as confirmed.
