# Building GTA IV for PS4

The PS4 target uses the Graine/ReXGlue application and the Orbis RADV/Vulkan
bundle. The target is configured for the PS4's AMD Jaguar CPU
(`-march=btver2`, AVX disabled); see [CMakeLists.txt](CMakeLists.txt) for the
actual target flags and platform checks.

## Supported clean build

The documented clean-build host is Linux x86-64. Required host tools include
Git, CMake, Ninja, NASM, Python 3, curl and sha256sum. The Orbis SDK bundle,
host DXC, module stubs and package tool are external inputs. Their expected
fingerprints are checked by the scripts; do not silently replace them.

From a fresh checkout:

```sh
ps4/build-clean.sh
```

The script initializes the required submodules, applies the committed PS4
patches, verifies the SDK bundle and DXC files, obtains the pinned zlib
headers, configures the PS4 CMake project and builds target `gta4`. Set
`PS4_SDK_BUNDLE`, `PS4_BUILD_DIR`, `PS4_DXC_ROOT`, `PS4_TMP_DIR` or
`PS4_BUILD_JOBS` to override defaults. `PS4_BUILD_JOBS` accepts 1–4; on a
memory-constrained host, start with one job. Do not increase parallelism
without observing peak memory and build stability.

The build produces two different executables:

- `glue/gta4-recomp/eboot.bin`: the Orbis executable for the PS4 package.
- `glue/gta4-recomp/gta4`: the host-side ELF used for host/emulator tooling and
  symbolization.

**Never package the host ELF as `eboot.bin`.** See [AGENTS.md](../AGENTS.md)
for the required hash comparison and package rules.

## Package

See [package/README.md](package/README.md). In summary:

1. Build the Orbis EBOOT.
2. Stage only the approved package inputs and the Orbis EBOOT.
3. Verify the GP4 manifest has no game-data entries and exactly matches staged
   files.
4. Confirm the staged EBOOT matches the generated Orbis EBOOT.
5. Build with `PkgTool.Core pkg_build`.
6. Run `PkgTool.Core pkg_validate --verbose`; do not distribute a failed PKG.
7. Keep the matching unstripped ELF and SHA-256 manifest with the build record.

The package must not include Xbox 360 game data. Game files remain user-provided
and local to the console under `/data/LibertyRecomp/game`.

## GitHub Actions

The current workflow is [`.github/workflows/ps4.yml`](../.github/workflows/ps4.yml):

- Triggers on manual `workflow_dispatch` and pushes to `main` (except changes
  matching the workflow's Markdown/docs path exclusions).
- Runs on `ubuntu-24.04` hosted runners.
- Installs the pinned LLVM 19 toolchain and build utilities.
- Downloads checksum-pinned Orbis SDK, DXC and OpenSSL 1.1 archives.
- Checks out a pinned `orbis-win` revision and builds module stubs, then checks
  the expected stub hashes.
- Runs `ps4/build-clean.sh` and `ps4/package/build-package.sh`.
- Uploads the PKG, host ELF, SHA256SUMS and package validation log as a
  short-retention workflow artifact.

A successful workflow establishes that the configured build and package steps
completed in CI. It does **not** establish that the package boots or runs
correctly on a physical PS4, nor does it establish any FPS result. Console
validation must be recorded separately with the exact source revision and
matching EBOOT/ELF hashes.

## Troubleshooting and provenance

- Preserve the SDK fingerprint checks and module-stub hashes.
- Do not use a profile with an ELF from a different EBOOT.
- If the renderer or a header it includes is rebuilt on a low-memory host,
  follow the conservative build parallelism guidance in [AGENTS.md](../AGENTS.md).
- Record toolchain versions, submodule SHAs, non-default flags and output
  hashes for every published build.
- Never commit game data, keys, saves, console identifiers or proprietary
  binaries.
