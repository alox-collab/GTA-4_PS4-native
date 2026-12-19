# PS4 generated guest-store guard audit

**Audit date:** 2026-12-19  
**Repository baseline:** `c2ee654d000afa2a6b28a7813a71d917f6105b65`  
**Local source inventory:** UCRT64 checkout `6752338`, collected before fast-forwarding the local branch to the baseline above  
**Scope:** generated PowerPC-to-host store macros and the PS4 executable-page write guard  
**Change type:** documentation only; no source, generated code, configuration, build, or package changes

## Executive finding

The reported 182,634 `REX_STORE_U32(` matches are static source occurrences, not runtime executions. More importantly, the current generated header makes the two-range PS4 store guard conditional on `REX_PS4_STORE_GUARD`. The guard is therefore not unconditionally present in the normal macro branch. The exact compile definition for a particular console EBOOT must be checked before claiming that every guest store pays the guard comparisons.

This audit does not establish a performance win. It narrows the question to the effective build configuration, any separate generated trace checks, and matched runtime profiling.

## 1. Local UCRT64 source inventory

The user-provided UCRT64 report ran:

```bash
grep -Rh 'REX_STORE_U32(' "$D"/gta4_recomp.*.cpp | wc -l
```

Reported result: **182,634 textual matches**.

The same report counted non-preprocessor source occurrences per shard. The highest reported files were:

| Generated shard | Reported occurrences |
|---|---:|
| `gta4_recomp.87.cpp` | 4,572 |
| `gta4_recomp.57.cpp` | 3,579 |
| `gta4_recomp.88.cpp` | 3,461 |
| `gta4_recomp.58.cpp` | 3,435 |
| `gta4_recomp.63.cpp` | 3,413 |

These values describe source text in the pre-sync local checkout. They do not measure:
- how often any store executes at runtime;
- how many stores occur in one frame or one scene;
- which generated functions are hot;
- whether a given store address falls inside either protected range; or
- how much time a guard branch costs on Jaguar.

The inventory should be repeated after syncing the local checkout if a current-source count is needed.

## 2. Current generated macro behaviour

In the current repository baseline, `glue/rexglue-sdk-main/gta4-recomp/generated/gta4_init.h` defines the guarded PS4 store macros only under:

```cpp
#if REX_PLATFORM_PS4 && defined(REX_PS4_STORE_GUARD)
```

The optional guard checks:
- `0x8285e000 <= address < 0x82860000`
- `0x82513000 <= address < 0x82514000`

When the condition is not enabled, the fallback `REX_STORE_U8/U16/U32/U64` macros perform the direct volatile store, retain the normal `REX_TRACE_GUEST_ADDR_OP` hook, and apply the relevant endian conversion.

The reviewed `ps4/CMakeLists.txt` and PS4 target configuration excerpts did not show an explicit `REX_PS4_STORE_GUARD` definition. This is not a definitive statement about every generated compile command or external build override. For a tested EBOOT, inspect the exact compile command or `compile_commands.json` and preserve it with the build identity.

## 3. Historical console evidence

The dated `ps4/HANDOFF-2026-11-02.md` records:

- **XCVIII:** the guard did not fire during the reported gameplay test. The same entry records about 41.5 ms at roughly 1,050 draws in an idle scene and 53–55 ms at roughly 1,600–1,800 draws in text/city scenes.
- **XCIX:** the generated PS4 store macros were changed so the executable-page guard was enabled only under `REX_PS4_STORE_GUARD`; ordinary stores were used otherwise. The entry records `.text` changing from 73.27 MB to 69.12 MB.

These are historical notes tied to their own builds and logs. They do not prove the current EBOOT's effective compile definition, and the recorded code-size change is not an FPS result.

## 4. Separate explicit trace checks

The inspected region of `gta4_recomp.2.cpp`, in `sub_8217B3C8`, contains explicit PS4-only range checks around selected store sites. Those checks call `GTA4_Ps4GuestStoreTrace()` and are separate from the optional `REX_STORE_*` macro guard.

The supplied inventory did not count all such explicit call sites or establish their dynamic frequency. The repository config currently records `gta4_ps4_trace = false`, but a file value alone does not prove the effective setting loaded by a particular console run. Do not remove these checks based only on the 182,634 macro occurrence count.

## 5. Recompiler sample evidence worth preserving

The handoff's historical line-level analysis of hot recompiled guest-code samples reports:

| Classified work | Share |
|---|---:|
| Memory access to game data | ~36% |
| Arithmetic | 23% |
| Compare / branch | 9% |
| Calls | 9% |
| Stack work | 5% |
| Call-site register synchronization (mostly XER and CR6) | ~7% |
| LR | 2.6% |

The handoff describes the analysis as using debug-line objects for hot files and covering about 60% of render-thread guest samples. These are sample-classification percentages from a historical analysis, not a complete CPU profile, not shares of total frame time, and not measurements from the current baseline. They suggest that memory access and call/register handling deserve targeted profiling, but they do not justify removing checks or synchronization.

## 6. Required next checks

1. On the exact local checkout, verify whether `REX_PS4_STORE_GUARD` appears in generated compile commands, CMake cache entries, build scripts, or toolchain-provided definitions.
2. Record the source commit, compiler/toolchain fingerprint, compile command, EBOOT hash and matching unstripped ELF hash.
3. Count explicit `GTA4_Ps4GuestStoreTrace()` call sites separately from `REX_STORE_U32` occurrences.
4. Identify whether those explicit checks belong to hot generated functions using a matched profile.
5. If the optional macro guard is active in a tested build, inspect the generated host assembly and compare a controlled guard-on/guard-off build only if correctness and protected-page fault behaviour remain preserved.
6. Do not treat code-size reduction, source occurrence counts, or a diagnostic snapshot as evidence of improved frame time. Use repeated normal gameplay runs and a separate profiling run.

## Evidence boundary

This document records a source audit and historical notes. It does not claim that the store guard is active in the current console binary, that the explicit trace checks are a major bottleneck, or that removing either mechanism improves FPS. Any runtime claim requires the exact tested build and matched symbols.


## Addendum — generated-shard overrides found on 2026-12-20

A follow-up local Jupyter/Python scan inspected the `REX_STORE_U32` override context in all 89 generated `gta4_recomp.*.cpp` shards. It classified 87 overrides as unconditional, one (shard 2) inside `REX_PS4_STORE_GUARD`, and one (shard 70) inside `REX_PS4_GUEST_MEMORY_TRACE`. All 89 override bodies contained the textual token `0x8285e000u`.

This adds an important qualification to the header-only analysis above: generated shard-local `#undef` / `#define` blocks can replace the macro after `gta4_init.h` is included. Therefore, the conditional guard in the header alone does not establish the effective macro definition for every generated translation unit.

The classification is provisional. The scan tracks conditional nesting but does not fully evaluate all preprocessor expressions. It does not prove which branch is active in the exact PS4 build, whether the comparisons survive optimization, how often the affected stores execute, or whether they affect frame time. See [the generated-shard macro audit](GENERATED_STORE_MACRO_SHARD_AUDIT.md) for the full inventory, representative patterns and required verification steps.

No generated source, executable source, build configuration or runtime behaviour was changed.
