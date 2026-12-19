# Generated guest-store macro shard audit

**Audit date:** 2026-12-20  
**Repository:** `alox-collab/GTA-4_PS4-native`  
**Scope:** textual `REX_STORE_U32` macro overrides in the 89 generated `gta4_recomp.*.cpp` shards  
**Change type:** documentation only  
**Runtime status:** not yet established

## Executive finding

A local Jupyter/Python source scan classified the `REX_STORE_U32` override context in all 89 generated shards:

| Classification | Shards | Meaning |
|---|---:|---|
| Unconditional override | 87 | The shard contains a redefinition outside the tracked feature-condition blocks |
| `REX_PS4_STORE_GUARD` conditional | 1 | The override is inside the optional store-guard block |
| `REX_PS4_GUEST_MEMORY_TRACE` conditional | 1 | The override is inside the guest-memory-trace block |
| **Total** | **89** | All scanned shards contained the target macro override |

The 87 unconditional overrides contain a textual range check for the address range beginning at `0x8285e000u`. This is a significant source-level lead: the optional guard in `generated/gta4_init.h` does not, by itself, prove that the normal macro path is used in every generated translation unit. A later per-shard `#undef` / `#define` can replace the macro after the header is included.

**This is not yet proof of runtime overhead.** The scan classifies source/preprocessor context; it does not establish which macro branch survives the complete preprocessor state, what the compiler emits, whether the comparisons are optimized, how often the affected stores execute, or their contribution to frame time.

## 1. Inventory method and result

The local Jupyter/Python scan enumerated 89 generated `gta4_recomp.*.cpp` shards and searched each file for its `REX_STORE_U32` override and the `0x8285e000u` range-check token.

Reported counts:

- Generated shards scanned: **89**
- Shards with a `REX_STORE_U32` override: **89**
- Classified as unconditional by the script: **87**
- Classified inside `REX_PS4_STORE_GUARD`: **1** (shard 2)
- Classified inside `REX_PS4_GUEST_MEMORY_TRACE`: **1** (shard 70)
- Shards whose override text contains `0x8285e000u`: **89**

The scan's preprocessor-stack logic tracks conditional nesting and labels the relevant blocks. It does not fully evaluate all `#if`, `#elif`, and `#else` expressions as a real C/C++ preprocessor would. Treat the classification as a source audit that requires confirmation against the exact compiler preprocessing/compile commands.

## 2. Representative source patterns

### Shards classified as unconditional

The representative shard 0 pattern redefines `REX_STORE_U32` after including `gta4_init.h`. Its macro body checks whether the guest address is in:

```cpp
0x8285e000u <= address && address < 0x82860000u
```

For an address in that range, the macro calls the PS4 guest-store trace and write-allowed context helpers; otherwise it performs the normal volatile store with endian conversion.

The same general pattern was classified in 87 shards. This means the header's default macro branch is not sufficient evidence for the effective macro definition in those translation units.

### Shard 2 — optional store guard

Shard 2 places its store override inside:

```cpp
#if defined(REX_PS4_STORE_GUARD)
```

Its guarded macro contains the two protected ranges documented in [the store-guard audit](RECOMPILER_STORE_GUARD_AUDIT.md).

### Shard 70 — guest-memory trace conditional

Shard 70 places its override inside:

```cpp
#if REX_PLATFORM_PS4 && defined(REX_PS4_GUEST_MEMORY_TRACE)
```

This is distinct from the optional `REX_PS4_STORE_GUARD` block.

## 3. Important distinctions

Keep these quantities separate:

1. **Shard count:** 89 generated source files were scanned.
2. **Macro-definition count:** each scanned shard had a textual `REX_STORE_U32` override.
3. **Source expansion count:** prior inventory reported 182,634 textual `REX_STORE_U32(` occurrences in an earlier local checkout. That count is not a dynamic execution count and was collected at a different checkout.
4. **Compiled instruction count:** not yet established. The compiler may fold, simplify, or otherwise transform the checks.
5. **Runtime frequency and cost:** not yet established. No per-frame store count or matched profile has been produced for this finding.

The macro's call to a trace helper does not mean file I/O necessarily occurs on every store. The trace helper has its own runtime configuration gate. Conversely, a disabled trace setting does not by itself prove that the address comparison and branch have disappeared from generated machine code.

## 4. Relationship to the earlier header audit

The earlier [PS4 generated guest-store guard audit](RECOMPILER_STORE_GUARD_AUDIT.md) correctly described the conditional guard in `generated/gta4_init.h`, but its conclusion was incomplete for the generated shards: 87 shard-local overrides were not covered by that header-only observation.

The current finding does not invalidate the header inspection. It adds a second layer that must be checked: the macro definition active after each generated shard's own preprocessor directives.

## 5. Next verification steps

Before proposing a source change:

1. Identify the exact source commit and build directory used for the PS4 EBOOT under investigation.
2. Inspect the effective compile command for representative shards 0, 1, 2, 40, 70 and 88, including all `-D` definitions and forced includes.
3. Run the actual compiler preprocessor for representative shards and inspect the expanded `REX_STORE_U32` sites.
4. Inspect optimized host assembly/object code to determine whether the range comparison and branch remain.
5. Locate the generator or post-generation step that emits these shard-local macro overrides. Do not edit 89 generated files by hand.
6. If the checks remain in machine code, use a matched profile and controlled console A/B test to establish dynamic frequency and frame-time impact.
7. Preserve protected-page/write-fault semantics. Historical notes that a guard did not fire in an earlier test are not sufficient proof that it is safe to remove in every build or workload.

## Evidence boundary

This document records a local source-level classification. It does not claim that all 87 overrides are active in the tested EBOOT, that the checks survive optimization, that they execute frequently, or that removing them improves FPS. No source, generated code, build configuration, console configuration, game data, or runtime behaviour was changed.
