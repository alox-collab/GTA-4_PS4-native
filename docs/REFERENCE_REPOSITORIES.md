# Reference repositories and reuse policy

The project uses related repositories as technical evidence and source references. A result from another platform, branch, build, or console model is not a PS4 result until ported and validated.

## Reference map

| Repository | Role | What to inspect | Portability warning |
|---|---|---|---|
| [This repository](https://github.com/alox-collab/GTA-4_PS4-native) | Native PS4 implementation | PS4 source, build, packaging, renderer, profiling and handoff notes | Canonical implementation for this effort |
| [learning-gta4-ps4](https://github.com/alox-collab/learning-gta4-ps4) | Field-test evidence | Console logs, config experiments, overlay snapshots and analysis | Observations are tied to specific runs; raw logs may contain private identifiers |
| [plastikman/gta4-ps4](https://github.com/plastikman/gta4-ps4) | Historical PS4 upstream | Issues, PRs, renderer experiments, build and packaging history | Archived/historical state; verify exact commit and patch context |
| [elripalda/gta4-ps5](https://github.com/elripalda/gta4-ps5) | PS5 implementation reference | Compiler options, renderer, caches, memory and platform adaptations | PS5 hardware/SDK differs; never cherry-pick blindly |
| [OZORDI/LibertyRecomp](https://github.com/OZORDI/LibertyRecomp) | Core recompilation project | Generated code, ABI, memory access, platform abstraction and shared fixes | Preserve upstream compatibility and inspect current branch history |

## How to evaluate an upstream change

For every candidate:
1. Identify exact source repository, commit, PR/issue and license.
2. Read the full patch and surrounding code, not just its title or benchmark claim.
3. Identify platform-specific APIs, SDK assumptions, compiler flags and data structures.
4. Determine whether the change touches generated code, shared runtime, PS4 glue, Vulkan/RADV or packaging.
5. Check whether the same idea has already been tested and rejected in this repository's handoff or renderer notes.
6. Port as a separate patch/branch with a clear rollback path.
7. Build with pinned dependencies, run correctness tests, validate the package and test on the target console.
8. Publish the exact before/after evidence and any negative result.

## Candidate topics

- Historical PS4 issues and PRs: renderer logging stalls, audio scheduling, render-thread/recorder timing, draw-call and index-buffer overhead.
- PS5 reference: cached renderer settings and compiler/build configuration, only where the underlying API and semantics match.
- LibertyRecomp: generated-code correctness, memory access, ABI/register semantics and platform-neutral improvements.
- Field-test repository: workload selection, repeatable console route and configuration effects.

## Avoid duplicate experiments

The historical PS4 notes already describe experiments involving lower resolution, faster `memcmp`, spin locks, core affinity, seventh-core mode, recorder splitting, state caching, direct PM4, parallel Vulkan and audio scheduling. Several did not improve FPS in the conditions tested. Revisit only when new profiling or a materially different workload justifies it.

## Licensing and attribution

- Follow each repository's license and preserve required notices.
- GPL-3.0 source remains subject to GPL-3.0 obligations when redistributed.
- A PS5 implementation or fork's license does not override the license of imported code.
- Do not copy proprietary SDK binaries, game assets, keys, executables, saves or private console data.
- Keep an attribution record for every imported patch: origin URL, commit, license, local modifications and validation status.

## Collaboration workflow

Claude and ChatGPT can independently review the same public source and compare technical proposals, but neither tool should be represented as directly connected to or speaking for the other. Share commit hashes, diffs, logs and benchmark reports between reviewers. Resolve disagreements by source inspection and reproducible measurements.
