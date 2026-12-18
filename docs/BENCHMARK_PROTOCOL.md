# PS4 performance benchmark protocol

## Purpose

Compare two builds under controlled conditions. The aim is to detect real frame-time improvements without confusing scene variation, logging overhead, thermal changes, profiling overhead or mismatched symbols with optimization.

## Before the run

Record:
- Console model/revision and firmware/runtime environment.
- Repository commit and submodule revisions.
- Build preset, compiler/linker versions, SDK fingerprint and all non-default flags.
- EBOOT SHA-256 and matching unstripped ELF SHA-256.
- Package SHA-256 and package validation output.
- Game/config version and config-file SHA-256.
- Save file identity (never publish the save itself), starting location, weather/time if controllable, traffic/pedestrian conditions and route.
- Ambient/thermal state if available.

Never compare profiles against an ELF from another build. This repository's build instructions explicitly distinguish the host executable from the Orbis EBOOT; only the Orbis EBOOT belongs in the console package.

## Test matrix

Use one fixed route with at least three segments:
1. Low-complexity scene (control).
2. Typical driving / mixed traffic.
3. Dense city scene (stress).

Use the same save and route for each candidate. Keep test duration consistent (for example, 3–4 minutes per run) and perform at least three normal runs per build. If the console is restarted or the game is reinstalled, record it.

For A/B tests, alternate build order where practical (A-B-B-A) to reduce order and thermal bias. Do not change more than one variable between builds.

## Separate run types

### Normal performance run
- Use the normal release config.
- Keep verbose logging and CPU sampling disabled unless the normal user configuration enables them.
- Capture frame-time/FPS data with the least intrusive supported method.
- Do not compare it to a profiling-enabled run.

### Profiling run
- Enable only the relevant sampler/timers.
- Capture render-thread, handoff, worker, recorder and GPU wait data where supported.
- Keep the exact EBOOT and matching ELF together.
- Treat profiler overhead as a measurement condition; do not quote profiling FPS as normal gameplay FPS.

### Stability/feature run
- Test boot, loading, cutscenes, menus, driving, combat, audio, controller disconnect/reconnect, suspend/resume if applicable, and extended play.
- Record crashes, visual corruption, missing effects, audio gaps, input loss and streaming stalls.

## Metrics

Minimum:
- Average and median FPS.
- Frame-time median, 95th, 99th percentile and maximum.
- Number/frequency of frames over 33.33 ms (30 FPS budget) and 16.67 ms (60 FPS budget).
- Longest hitch and its correlated event.
- Render-thread, handoff, worker and recorder time/frame.
- Draws and commands/frame.
- GPU execution/wait where available.
- Memory usage by domain.
- Audio underruns/gaps and input issues.

Report all runs individually and the aggregate median/range. Never report only the best run.

## Pass/fail rules

A candidate passes performance only when:
- The improvement exceeds normal run-to-run variation.
- The same workload and configuration were used.
- Long-frame behaviour does not materially worsen.
- Visual, audio, input and gameplay checks pass.
- Package validation and boot are successful.

A candidate is inconclusive if the run count is too small, scene conditions differ, the ELF does not match, or profiling overhead differs. Re-run instead of claiming a win.

## CSV/report schema

Recommended columns:

`build_id,commit,console,firmware,config_sha256,run_id,scene,route,duration_s,avg_fps,median_fps,frametime_p50_ms,frametime_p95_ms,frametime_p99_ms,frametime_max_ms,frames_over_33_33ms,frames_over_16_67ms,render_thread_ms,handoff_ms,worker_ms,recorder_ms,gpu_wait_ms,draws_per_frame,audio_gaps,memory_notes,stability_notes`

## Privacy and preservation

- Keep raw logs with personal/profile identifiers private; sanitize before publishing.
- Do not upload game files, keys, saves, console IDs or copyrighted assets.
- Preserve raw test data separately from derived summaries and include a reproducible analysis script where possible.
