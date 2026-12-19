# Project roadmap

**Scope:** native GTA IV on PS4. This roadmap is an engineering plan, not a feature or frame-rate guarantee.

## Goals

- Primary performance objective: a stable, repeatable 30 FPS in representative gameplay.
- Stretch objective: investigate whether 60 FPS is feasible after the 30 FPS path is understood.
- Non-negotiable quality gates: boot reliability, correct rendering, stable gameplay, continuous audio, working input, and recoverable builds.
- Improve visual quality only within a measured CPU/GPU/memory budget.

A 30 FPS frame has 33.33 ms available; a 60 FPS frame has 16.67 ms. The full frame pipeline must fit those budgets, including game logic, generated guest code, render-thread handoff, recorder/driver work, GPU execution, synchronization, streaming and audio.

## Evidence-led phases

### Phase 0 — Establish a trustworthy baseline

- Identify the exact source commit, submodule revisions, SDK bundle, DXC, module stubs, build flags, EBOOT hash and matching ELF hash.
- Produce a clean EBOOT and game-free package using the documented scripts.
- Confirm package validation, install and launch on the target console.
- Record console model/revision, firmware/runtime, config hash, save, start location, route, scene and run duration.
- Capture at least three normal runs and a separate profiling run.
- Report frame-time distribution, average/median FPS, 1% low or equivalent long-frame metric, render-thread time, handoff time, recorder time, GPU wait, memory and audio gaps.
- Preserve the general REX log and the separate guest trace for diagnostic runs; record their exact paths and the tested build/config identity.
- Distinguish short-hitch snapshots, prolonged-hang snapshots, periodic CPU sampling and the native renderer profiler. Record which mechanism was enabled and its likely instrumentation overhead.
- Verify the active console config rather than assuming that a repository TOML value is the effective runtime value.

**Gate:** do not tune until the baseline can be reproduced and profiles are symbolized against the exact ELF from the tested EBOOT. Do not treat a watchdog snapshot as a normal performance profile.

### Phase 1 — Low-risk hot-path cleanup

Investigate only profile-confirmed work:
- Remove or gate diagnostics from per-draw/per-command hot paths; read diagnostic flags once per frame where semantics allow.
- Reduce redundant lookups and repeated state decoding.
- Preserve trace visibility for startup and crash diagnosis; do not cap event streams in a way that hides later progress.
- Re-run the same scene and capture method.

**Gate:** accept only if timing improves beyond run-to-run noise and visual/audio/gameplay tests remain clean.

### Phase 2 — Recompiler and generated-code cost

Profile guest-code execution separately from host renderer work:
- Count guest instructions/calls and characterize hot functions.
- Inspect generated PPC-to-host code, memory access helpers, register synchronization and call-site save/restore.
- Audit generated memory macros together with their compile-time feature gates; source occurrence counts are not runtime execution counts.
- Trace the provenance of the 89 shard-level `REX_STORE_U32` overrides identified in the 2026-12-20 source inventory; verify preprocessing and emitted machine code before considering any change.
- Audit aliasing, alignment and memory access fast paths for correctness before changing them.
- Evaluate compiler flags and LTO in isolated build variants.
- Compare code size, compile/link memory, instruction counts where available, frame-time percentiles and stability.

Do not assume static recompilation has a large per-frame translation cost: once guest code is generated/compiled, much of the runtime cost is execution of the generated code and its memory/host-runtime helpers. Measure the actual pipeline.

### Phase 3 — Render-thread handoff and recorder

The historical renderer analysis found meaningful work on both sides:
- Render-thread handoff: command validation/copying, lock/staging/publish, state deltas and hook glue.
- Recorder: command iteration, draw recording, state binding, texture preparation, pipeline lookup and submission.

Possible future experiments:
1. Move preparation that does not require a Vulkan command buffer to the worker.
2. Avoid transporting redundant state-change commands only if the device state can be captured with equivalent semantics.
3. Cache pipeline/descriptor/texture bindings with correct invalidation and lifetime rules.
4. Batch uploads or skip redundant Vulkan state only when ordering and barriers remain correct.

These are medium/high-risk architecture changes. The previous renderer-rework note estimated potential gains but explicitly did not validate a complete prototype. Do not treat those estimates as achieved performance.

### Phase 4 — Memory, streaming and asset pipeline

- Measure allocation churn, retained resources, cache hit/miss rates, decompression and streaming stalls.
- Separate host RAM, guest memory, GPU allocations and driver telemetry; do not add overlapping memory domains.
- Investigate texture/index-buffer conversion and reuse only with correctness checks and representative asset workloads.
- Keep all proprietary game data local and out of Git and packages.

### Phase 5 — Audio and scheduling

- Preserve continuous audio while measuring mixer callback duration, wake latency, XMA decode and underruns.
- Treat audio thread priority/core affinity as a trade-off: a change that improves audio but consumes frame-critical CPU time is not a free optimization.
- Avoid changing audio and renderer scheduling in the same experiment.

### Phase 6 — Frame pacing and visual quality

After CPU-side bottlenecks are reduced:
- Examine frame limiter, present cadence, queue depth and long-frame causes.
- Test resolution, upscaling, shadows, reflections, effects and draw distance independently.
- Upscaling does not restore missing texture detail; higher-quality assets and filtering are separate workstreams.
- Verify cutscenes, menus, gameplay and transitions with the same timing rules.

### Phase 7 — Controller and user-facing features

- Maintain the existing SDL-owned controller lifecycle.
- Validate DualShock 4 wired and Bluetooth behaviour independently.
- Keep implemented features distinct from ideas requiring new game logic or unsupported transport.
- Do not claim DualSense-only effects exist on DualShock 4.

## 30 FPS and 60 FPS decision gates

**30 FPS:** pursue only when repeated runs show the complete frame pipeline consistently below 33.33 ms, including difficult scenes and long-frame tails. Averages alone do not pass the gate.

**60 FPS:** begin a serious feasibility track only after 30 FPS is stable and profiling indicates a plausible route to a 16.67 ms frame budget. If the measured irreducible game/CPU work is substantially above that budget, document the ceiling rather than masking it with a counter or frame cap.

## Experiment template

Every change must record:
- Hypothesis and profile evidence.
- Exact files/lines and upstream provenance.
- Risk and expected side effects.
- Build commit, toolchain fingerprint, flags, EBOOT/ELF hashes.
- One changed variable.
- Test hardware, scene, config, run count and raw logs.
- Before/after distributions, not just peak FPS.
- Visual, audio, input, gameplay and crash checks.
- Decision: keep, revert, or gather more evidence.

## Stop conditions

Revert or stop when a change causes a crash, incorrect rendering, audio regression, input regression, package validation failure, materially worse long-frame behaviour, or gains smaller than measurement noise.
