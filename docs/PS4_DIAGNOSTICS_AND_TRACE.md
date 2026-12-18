# PS4 diagnostics, hitch detection and guest trace

**Status:** source-audit notes; not a performance result.  
**Scope:** PS4-specific diagnostics visible in the inspected source excerpts.  
**Last reviewed:** 2026-12-19.

This document explains which diagnostics are available, what triggers them, where known trace writes go, and what is not yet proven. It is intended to prevent a hitch report, a hang report, a CPU sampling profile and a normal FPS benchmark from being treated as equivalent evidence.

## 1. Known output channels

| Channel | Known behaviour | Important limitation |
|---|---|---|
| REX application log | General application logging; historical handoff notes describe rotation under `/data/Liberty Recompiled/logs/`. | Rotation can discard older entries. Do not rely on it as the only copy of high-volume or time-correlated trace data. |
| Guest trace file | Direct PS4 trace writers in the inspected source append to `/data/LibertyRecomp/logs/gta4-guest-trace.txt`. | This is a separate path from the general REX log. Not every diagnostic function is proven to write here. |
| klog / system output | Separate system-level diagnostic channel. | It does not contain all title/application output. |
| Conditional ps5diag trace sink | `g_trace_sink` is initialized to `nullptr`; `SetTraceSink()` assigns it; `SampleAllThreads()` forwards its anchor and per-thread stack lines only when the pointer is non-null. | A recursive search of `glue/rexglue-sdk-main/src` found the definition and uses but no call site for `SetTraceSink(...)`. This search scope does not prove that no registration exists elsewhere in the full repository or in generated/platform code. Until a caller is found, treat stack mirroring into the direct guest trace as unverified. |

### Direct guest-trace writes observed

The inspected source contains direct append writers using:

```text
/data/LibertyRecomp/logs/gta4-guest-trace.txt
```

Observed call sites include:

- `src/core/memory_ps4.cpp`: guest memory / direct-alias diagnostics and fault-path observations.
- `src/graphics/gta4_native/graphics_system.cpp`: selected GPU-stall and frame-ring diagnostics.

These direct writers use append mode. The existence of this path does not prove that all stack samples, watchdog output or REX log messages are mirrored there.

## 2. Hitch watcher: short stalls during gameplay

The inspected `Ps5HitchWatch()` loop:

- wakes approximately every 20 ms;
- ignores the early startup period until at least 900 presents have occurred;
- requires a valid last-present timestamp;
- triggers when no new present has occurred for at least 300 ms;
- is gated by `ps5_hang_reports`;
- avoids sampling the same present count repeatedly; and
- enforces a 20-second minimum interval between samples.

When triggered, it writes a `ps5 hitch` message to the REX log and calls `rex::ps5diag::SampleAllThreads()`.

**Interpretation:** this is a targeted diagnostic snapshot for a gameplay hitch or short freeze after the game has started presenting. It is not a continuous CPU profiler and does not measure normal per-frame cost.

## 3. Hang monitor: prolonged lack of presents

The inspected `Ps5DiagMonitor()` loop wakes every 10 seconds. Its diagnostics include:

- a one-time report of clock resolution, host tick frequency, process CPU affinity and page size;
- checks for registered wait slots while presents remain stuck;
- wait reports when a registered wait has lasted more than five seconds;
- guest caller/back-chain information where the recorded guest stack is readable; and
- up to two `SampleAllThreads()` snapshots when `stuck_ticks` reaches 3 and 6, provided `ps5_hang_reports` is enabled.

Because the monitor's tick is 10 seconds, the 3rd and 6th consecutive no-present checks correspond nominally to about 30 and 60 seconds of no presents. This is a coarse watchdog cadence, not a precise wall-clock guarantee.

The wait-slot caller walk is guarded by stack bounds, alignment and readable-memory checks. It should be treated as best-effort diagnostic context, not a complete unwind.

## 4. Separate periodic CPU sampler

The `Ps4Profiler()` / `ps4_cpu_sampler` path is separate from the hitch and hang watchers:

- the profiler thread starts independently;
- when sampling is enabled, it samples registered threads at approximately 10 ms intervals (100 Hz);
- periodic reports are emitted on a roughly 30-second cadence; and
- when sampling is disabled, the thread still performs its slower periodic loop and other non-sampling duties, but does not perform the 100 Hz `ProfileTick()` sampling pass.

The inspected `ps4/configs/native.toml` explicitly sets:

```toml
ps4_cpu_sampler = false
```

This establishes the repository config value, not necessarily the effective value on a particular console. The actual config path must be checked for the tested package/runtime before claiming the sampler was disabled at runtime.

Sampling every thread at 100 Hz has overhead. A sampler-enabled run must be labelled as a profiling run and must not be compared directly with a normal performance run without accounting for that overhead.

## 5. Separate native renderer profiler

The detailed native renderer profiler is another independent mechanism. It depends on the diagnostics policy enabling the `native-profiler` category; a visible FPS counter or ordinary `logging` diagnostics does not by itself enable it.

Do not turn on every diagnostics category as a shortcut. Historical handoff notes document severe hot-path overhead from broad diagnostic categories, including full diagnostic snapshots and high-volume per-draw logging.

Before enabling a profiler, inspect the active config and policy, identify the exact output path, and choose only the category needed for the question being investigated.

## 6. What each mechanism can answer

| Question | Appropriate evidence | Not sufficient by itself |
|---|---|---|
| Why did the game stop presenting for a few hundred milliseconds? | Hitch watcher snapshot, correlated frame/present timeline and guest trace | Average FPS or a single FPS-counter reading |
| Why did the game remain frozen for tens of seconds? | Hang-monitor wait slots, stack samples, guest trace and symbolized guest addresses | General log excerpt without timestamps/correlation |
| Which host threads consume CPU during a controlled profile? | CPU sampler report, exact matching symbols and a profiling-run record | Hitch snapshot alone |
| How much time does the native renderer spend in its stages? | Native renderer profiler with its required policy category enabled | `ps4_cpu_sampler` alone |
| Did an optimization improve gameplay performance? | Repeated normal benchmark runs using the same build conditions and scene protocol | Any diagnostic snapshot or profiler-enabled FPS alone |

## 7. Recommended evidence workflow

1. **Normal baseline first.** Keep the normal gameplay configuration. Record the exact source commit, submodule revisions, config hash, EBOOT SHA-256, matching unstripped ELF SHA-256, package hash, console model/firmware, save, scene and route.
2. **Capture repeatable performance runs.** Use the benchmark protocol and at least three normal runs. Record frame-time percentiles and long-frame counts, not only average FPS.
3. **Use hitch/hang diagnostics when the symptom occurs.** Preserve both the REX log and the guest trace. Keep their timestamps and run/build identity together.
4. **Use one targeted profiler for a separate profiling run.** Enable only the relevant sampler or renderer-profiler category. Record that instrumentation was enabled and do not present its FPS as normal gameplay FPS.
5. **Symbolize only against the matching build.** Keep the unstripped ELF from the exact EBOOT build. Do not symbolize a profile with an ELF from a different package revision.
6. **Change one variable at a time.** A diagnostic configuration change is not an optimization. First establish what it measures and its overhead.
7. **Publish sanitized evidence only.** Remove console identifiers, account/profile data, save data, credentials and proprietary game assets. Keep raw logs private when they contain personal or machine-specific details.

## 8. Open verification items

The following points remain unverified by the excerpts reviewed so far:

- Whether `SetTraceSink(...)` is called anywhere outside the searched `glue/rexglue-sdk-main/src` tree (for example in another repository directory, platform-specific integration, generated code or a linked component).
- If a registration caller exists, what callback it installs and whether that callback writes to `/data/LibertyRecomp/logs/gta4-guest-trace.txt`.
- Whether `SampleAllThreads()` stack lines are mirrored to the direct guest trace at runtime; the current source search has not established this.
- The exact effective `ps5_hang_reports` value on the console for a given package/config.
- The exact config file loaded by the tested console build and whether it overrides `ps4_cpu_sampler`.
- Whether every diagnostic message emitted by `SampleAllThreads()` is mirrored to the trace sink or only to the REX logger.
- The source commit and binary hashes corresponding to any particular console trace being analyzed.

Do not fill these gaps by inference. Resolve them from the active source revision, config-loading path and a sanitized console run record.

## 9. Source locations reviewed

The audit excerpts identify these source locations (line numbers can move as the source changes):

- `glue/rexglue-sdk-main/src/ui/windowed_app_main_sdl.cpp`: `Ps5HitchWatch()`, `Ps5DiagMonitor()`, `ps5_hang_reports`.
- `glue/rexglue-sdk-main/src/core/ps5_diag.cpp`: `g_trace_sink` null initialization, `SetTraceSink()` setter, and conditional forwarding in `SampleAllThreads()`. No setter caller was present in the searched `glue/rexglue-sdk-main/src` results.
- `glue/rexglue-sdk-main/src/core/memory_ps4.cpp`: direct guest trace writer and memory diagnostics.
- `glue/rexglue-sdk-main/src/graphics/gta4_native/graphics_system.cpp`: selected direct guest-trace writes and renderer diagnostics.
- `glue/rexglue-sdk-main/src/ui/windowed_app_main_sdl.cpp`: `Ps4Profiler()` and `ps4_cpu_sampler`.
- `ps4/configs/native.toml`: repository's configured `ps4_cpu_sampler = false` value.

This is a source-audit note, not proof that a particular console binary contains these exact lines. Every console result must be tied to its exact source commit and matching EBOOT/ELF pair.
