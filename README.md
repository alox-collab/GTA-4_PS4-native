# GTA-4_PS4-native
GTA IV on PS4 — Native Performance Optimization Roadmap

Technical Research & Engineering Notes
Last updated: December 17, 2026
Author: @aloxdevolop
Target platform: PlayStation 4 Fat (Base Model)
Project: GTA IV Native PS4 Port

1. Project Overview

This document investigates how to improve the performance, stability, and overall playability of the native GTA IV port on PlayStation 4 hardware.

The objective is straightforward:

Improve the existing native PS4 implementation by identifying and reducing its CPU-side bottlenecks, without relying on Wine, OrbisDesk, remote execution, or external compatibility layers.

The project already has a working native implementation. The immediate challenge is not getting the game to boot; it is making the existing implementation run more efficiently on the limited hardware resources of the original PS4.

This is an engineering investigation, not a promise of a particular frame rate. Every proposed optimization must be built, tested, and measured on actual hardware before being considered successful.

Current performance baseline
Metric	Current observation
Hardware	PS4 Fat
Rendering API	Vulkan
Runtime	Native PS4 implementation
Observed performance	Approximately 15–20 FPS
Primary suspected limitation	CPU performance
Resolution experiment	720p did not produce a measurable FPS improvement
Main optimization target	Render-thread and Vulkan command-recording overhead

The 15–20 FPS range comes from actual console testing. Performance varies considerably depending on scene complexity.

These figures should be treated as a baseline for this particular hardware and test configuration, not as a universal benchmark.

2. Project Architecture and Research Sources

The optimization work draws on four related repositories, each serving a different purpose.

2.1 Native PS4 implementation

Main project:
https://github.com/alox-collab/GTA-4_PS4-native

This repository is intended to be the central location for the native PS4 implementation and its development.

The primary objective is to keep the project focused on native execution, PS4-specific rendering improvements, and reproducible performance testing.

2.2 PS4 field testing and performance documentation

Testing repository:
https://github.com/alox-collab/learning-gta4-ps4

This repository contains actual PS4 Fat testing observations, configuration experiments, runtime logs, and technical analysis.

It is particularly useful for distinguishing between:

Measured performance improvements.
Changes that produce no measurable difference.
Hardware-specific limitations.
Potential optimization opportunities that still require a new build.

The testing repository should remain separate from the implementation repository so that experimental measurements and development changes can be tracked independently.

2.3 PS5 implementation

Reference project:
https://github.com/elripalda/gta4-ps5

The PS5 implementation provides a useful reference for understanding how the same underlying project has been adapted to another PlayStation platform.

Potentially useful areas include:

Compiler configuration.
Rendering architecture.
Memory management.
Thread scheduling.
Platform-specific code.
Build configuration.

However, PS5 optimizations cannot automatically be considered suitable for PS4.

The PS4 and PS5 have different hardware capabilities, and each change must be reviewed and adapted independently.

2.4 Previous native PS4 port

Archived reference:
https://github.com/plastikman/gta4-ps4

This is an important historical reference for the PS4 implementation.

Its issues, pull requests, build scripts, renderer changes, and development notes provide useful information about previous experiments.

In particular, Issue #13 is an important starting point for investigating performance and stability improvements:

https://github.com/plastikman/gta4-ps4/issues/13

Important distinction: The archived repository also documents a later 30+ FPS result associated with OrbisDesk. That result must not be used as evidence of the performance of the native implementation investigated here.

This roadmap concerns native PS4 execution only.

2.5 Original recompilation project

Core project:
https://github.com/OZORDI/LibertyRecomp

LibertyRecomp is the underlying static recompilation project from which the platform-specific implementations originate.

It is important when investigating:

Generated game code.
Recompilation overhead.
Renderer architecture.
Memory access patterns.
Platform abstraction.
Shared code changes.

The PS4 optimization effort should preserve compatibility with the underlying project wherever practical, while allowing targeted PS4-specific improvements.

3. Current Performance Bottleneck

The strongest current evidence points toward CPU-side limitations rather than rendering resolution.

Reducing the resolution to 1280×720 did not produce a meaningful improvement in the observed frame rate.

This suggests that the GPU is not the only limiting component and that reducing pixel workload alone is unlikely to solve the problem.

3.1 Render thread

The game render thread performs substantial work related to the recompiled game code and the preparation of rendering commands.

Its workload includes:

Game-side rendering calculations.
Draw-call preparation.
State transitions.
Renderer communication.
Synchronization with the command-recording thread.
3.2 Vulkan command recorder

The Vulkan recorder is another major performance concern.

The available upstream profiling notes estimate that this thread can consume approximately 40–50 ms per frame in demanding workloads.

This is a significant amount of CPU time on the PS4's Jaguar architecture.

The recorder's work includes command generation, driver interaction, and submission overhead.

3.3 Why both threads matter

Reducing the workload of only one thread may not improve the final frame rate.

If the render thread becomes faster but the recorder remains saturated, the recorder can still determine frame completion time.

Likewise, reducing recorder overhead may expose the render thread as the next bottleneck.

The correct strategy is therefore to measure both threads and optimize the actual limiting component.

4. Highest-Priority Optimization Opportunities

The following changes deserve investigation.

None should be considered a confirmed performance improvement until validated on the PS4 Fat.

4.1 ThinLTO

Priority: High

The PS5 implementation provides a useful reference for ThinLTO configuration.

ThinLTO can perform link-time optimization across compilation units, potentially improving inlining and eliminating unnecessary overhead.

The PS4 build configuration should be inspected to determine whether equivalent support can be enabled safely.

Proposed experimental configuration for ps4/CMakeLists.txt:

cmake
option(GTA4_PS4_THINLTO "Enable ThinLTO for PS4" ON)

if(GTA4_PS4_THINLTO)
    add_compile_options(
        "$<$<COMPILE_LANGUAGE:C,CXX>:-flto=thin>"
    )

    add_link_options(-flto=thin)
endif()


This is an experimental proposal, not a verified working patch.

Before enabling it in production builds, verify:

Compiler compatibility.
Linker compatibility.
Static library compatibility.
Memory consumption during linking.
Correct generation of the final executable.
Runtime stability.

ThinLTO should be tested independently before combining it with other changes.

4.2 Renderer configuration caching

Priority: Medium

Investigate the cached_cvar.h implementation from the PS5 project.

The objective is to reduce repeated access to the renderer's settings registry.

If a setting is repeatedly queried during rendering, caching the value may reduce unnecessary lookup and synchronization overhead.

However, the expected benefit on PS4 is currently unknown.

The implementation must also preserve correct behavior when settings change at runtime.

4.3 Renderer command-recording optimization

Priority: Very High

The Vulkan recorder deserves particular attention because upstream profiling identifies it as one of the most expensive components.

Potential research areas include:

Reducing unnecessary command generation.
Avoiding redundant state changes.
Reducing repeated validation and lookup work.
Improving batching where rendering semantics permit.
Reducing CPU-side overhead in the Vulkan submission path.

These changes must preserve rendering correctness.

A lower command count is not automatically an improvement if it introduces synchronization, visual errors, or additional work elsewhere.

4.4 Draw-call and index-buffer overhead

Priority: High

A separate pull request in a related fork reportedly investigates texture and index-buffer processing overhead.

This is an interesting direction because the PS4's CPU limitations make per-draw overhead particularly important.

However, the reported changes have not been independently validated on the target console.

They should be evaluated as an isolated experiment rather than merged into the main implementation immediately.

5. Existing Upstream Research: Issue #13

Issue #13 in the archived PS4 repository contains several useful investigations:

https://github.com/plastikman/gta4-ps4/issues/13

The reported work includes:

Restoring the street minimap and GPS route.
Reducing periodic renderer logging stalls.
Improving audio mixer scheduling.
Investigating audio underruns.
Examining render-thread and recorder timing.
Exploring a leaner PS4-specific rendering path.

Some changes were reported on PS4 Slim hardware, with approximately 18–19 FPS.

These results should not be directly compared with PS4 Fat measurements without controlling for hardware and test conditions.

The most useful aspect of Issue #13 is its technical investigation, particularly the identification of rendering overhead and periodic stalls.

The patches should be reviewed individually before integration.

6. Build Infrastructure Without a Dedicated Development PC

A potential way to reduce dependence on local development hardware is GitHub Actions.

GitHub provides standard hosted Linux runners for public repositories with:

4 virtual CPUs.
16 GB RAM.
14 GB SSD storage.

Reference:
https://docs.github.com/en/actions/reference/runners/github-hosted-runners

However, the available PS4 build process has not yet been established as a reproducible GitHub Actions workflow.

A dedicated workflow would need to account for the existing toolchain dependencies and platform-specific build requirements.

Build environment requirements

The environment should be validated against the existing project scripts.

The current investigation identifies these dependencies:

Ubuntu 24.04.
Clang 19.
LLD 19.
CMake.
Ninja.
NASM.
OpenOrbis SDK.
DirectX Shader Compiler.
Required module stubs.
OpenSSL 1.1 compatibility for the packaging tools.

The build must also preserve the SDK fingerprint checks used by the project.

Build validation

A successful compilation is not sufficient.

The workflow must distinguish between:

Compilation success.
Linker success.
Executable generation.
Package generation.
Actual console boot and runtime validation.

The final build artifacts should be associated with the exact source revision and build configuration that produced them.

Storage is a particular concern: the hosted runner has 14 GB of SSD storage, while previous local build environments reportedly accumulated considerably more disk usage.

Therefore, the build environment must be measured before assuming that a complete clean build will fit.

Important: The resulting package should not contain copyrighted game assets. Game data remains user-provided and local to the console.

7. Recommended Development Roadmap

The following order minimizes unnecessary changes and makes performance results easier to interpret.

Stage	Objective	Success criteria
0	Reproduce the existing build	Package boots and baseline is reproduced
1	Review Issue #13	Patches are individually validated
2	Test ThinLTO	Measurable improvement in frame time
3	Investigate cached settings	Reduced renderer overhead
4	Evaluate texture/index-buffer changes	Reduced CPU workload without visual regressions
5	Profile both critical threads	Actual limiting workload identified
6	Investigate recorder overhead	Measurable reduction in recording time
7	Evaluate renderer architecture changes	Sustained improvement without stability regressions

Every stage should produce a separate build and a separate test report.

No optimization should be accepted solely because it appears theoretically faster.

8. Performance Testing Methodology

Reproducible measurements are essential.

Test conditions

Use:

The same PS4 Fat console.
The same game installation.
The same save file.
The same starting location.
The same route.
A consistent 3–4 minute test session.
At least two runs per build.

Avoid comparing different scenes because GTA IV's rendering workload changes substantially with scene complexity.

Logging

For normal performance measurements, use:

toml
log_level = "warn"


Excessive informational logging can introduce additional CPU overhead.

For dedicated profiling sessions, enable the relevant CPU sampler and capture timing options supported by the build being tested.

Do not compare profiling-enabled runs directly against normal performance runs.

ELF and profile matching

Each performance profile must be analyzed using the matching ELF from the exact build that generated it.

Using an unrelated executable can produce misleading profiling results and incorrect conclusions about CPU hotspots.

Measurements to record
Average FPS.
Frame-time distribution.
Long-frame frequency.
Render-thread execution time.
Recorder execution time.
Draw calls per frame.
Audio underruns.
Memory consumption.
Visual and gameplay stability.

The goal is to understand not only whether FPS improves, but why it improves.

9. Configuration Experiments

Some configuration changes can be investigated without modifying the source code.

Potential experiments include:

Reducing draw distance.
Reducing pedestrian density.
Reducing vehicle density.
Reducing other population density settings.
Increasing the native shadow update interval.
Disabling motion blur.

These changes should be evaluated independently.

Existing field testing suggests that configuration changes can produce effects smaller than normal scene-to-scene performance variation.

Consequently, no meaningful FPS improvement should be claimed without repeated measurements.

10. Previously Investigated Approaches

Several approaches have already been investigated in the upstream development work.

These include:

Lower rendering resolution.
Faster memory comparison.
Spin locks.
CPU core affinity changes.
Using the seventh CPU core.
Splitting the recorder workload.
State caching experiments.
Direct PM4 rendering experiments.
Parallel Vulkan approaches.
Compiler optimization flags.
Jaguar-specific tuning.
Audio mixer changes.

Some of these approaches produced no measurable FPS improvement in the reported tests.

This history is important because repeating unsuccessful experiments without a new hypothesis wastes development time.

Future work should prioritize changes that target previously identified bottlenecks rather than simply increasing the number of threads or changing CPU scheduling.

11. Realistic Performance Expectations

A locked 30 FPS target on the original PS4 should be treated as a long-term research objective, not an expected outcome.

The available evidence suggests that substantial CPU-side optimization would be required.

A renderer rework previously discussed upstream was estimated to provide approximately 2–3 additional FPS on PS4 Pro hardware, with significant implementation effort and rendering risk.

That estimate is not a benchmark and cannot be directly transferred to PS4 Fat.

The most reasonable immediate objective is to achieve measurable, repeatable improvements over the existing 15–20 FPS baseline.

Stability, consistent frame pacing, working audio, and correct rendering are equally important.

12. Legal and Distribution Considerations

This is an unofficial research and development project.

The licensing of the recompilation framework does not automatically grant rights to distribute Rockstar Games' copyrighted game assets or proprietary materials.

The repositories should avoid distributing:

Original game assets.
Copyrighted game data.
Proprietary executables.
Game-specific keys.
User save files.
Personal console identifiers.

Only legally distributable source code, configuration files, documentation, and independently generated testing data should be published.

Users should provide their own legally obtained game data.

The licensing terms of each upstream repository must be reviewed before redistributing modified code.

13. Immediate Priorities

The next development cycle should focus on the following:

Establish a reproducible baseline build.
Review and validate the changes documented in Issue #13.
Investigate ThinLTO as an isolated compiler experiment.
Measure the render thread and Vulkan recorder independently.
Review the PS5 implementation for portable optimizations.
Investigate draw-call and index-buffer overhead.
Establish a reliable automated build environment.
Publish repeatable PS4 Fat benchmark results.

The guiding principle is simple:

Measure first. Identify the bottleneck. Change one thing. Build. Test. Compare.

The objective is not to make the source code look more optimized. It is to make GTA IV run measurably better on real PS4 hardware.

14. References and Related Projects

The following repositories form the technical foundation of this investigation.

Repository	Research purpose
GTA-4_PS4-native	Main native PS4 project
learning-gta4-ps4	Hardware testing and performance research
gta4-ps5	PS5 implementation and optimization reference
gta4-ps4	Previous PS4 implementation and historical research
LibertyRecomp	Original recompilation framework
Additional technical references
PS4 Issue #13 — Performance and stability research
GitHub Actions — Hosted runner specifications

Project status: Research and optimization in progress.

Primary target: Native GTA IV performance on PS4 Fat.

Development philosophy: Reproducible testing, minimal regressions, and measurable CPU-side optimization.


## Source and credits

Code imported from [plastikman/gta4-ps4](https://github.com/plastikman/gta4-ps4) at `fe33574` (GPL-3.0, history kept), which builds on [elripalda/gta4-ps5](https://github.com/elripalda/gta4-ps5). Its original README is in [UPSTREAM-README.md](UPSTREAM-README.md).
