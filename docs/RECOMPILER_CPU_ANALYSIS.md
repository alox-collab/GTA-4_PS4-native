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
