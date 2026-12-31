---
author: Dominic Etienne Charrier (domcharrier)
created: 2026-12-31
modified: 2026-12-31
status: draft
---

# Python bindings for the ROCm compiler

This RFC decides where the Python bindings for the ROCm compiler live, how they track their headers, and how TheRock builds and ships them. These bindings cover the Code Object Manager (comgr), the LLVM C API, and Clang's Python bindings. Their headers come from ROCm/llvm-project, which [RFC0019](./RFC0019-Custom-Python-Bindings-Layering.md) does not cover, so the placement needs its own decision. [RFC0023](./RFC0023-HIP-Python-TheRock-Integration.md) covers the integration of the other HIP Python packages.

## Summary

- **Where.** The `rocm-bindings-compiler` package moves from the hip-python repository to `bindings/python/rocm-bindings-compiler/` in ROCm/rocm-systems, next to the other HIP Python packages and the `rocm-bindings-core` package it builds on. It does not go to ROCm/llvm-project, although its headers live there: that would make the lowest layer of TheRock's topology depend on rocm-systems at build time.
- **What it is.** A canonical Python project, as RFC0019 defines one. It holds generated Cython bindings for comgr and the LLVM C API, plus Clang's `clang/bindings/python` package, built against the installed ROCm. It builds with `pip`; it is not part of the LLVM build.
- **How it stays current.** The generated sources and the Clang files are committed. They follow the llvm-project revision TheRock pins in `compiler/amd-llvm`: a pin bump in TheRock regenerates them in a bot pull request in rocm-systems. A push to llvm-project that touches a bound header runs a report-only check right after it lands.
- **How it ships.** TheRock builds, validates and publishes it as RFC0019 describes for any binding: after the SDK wheels, from the same revision, pinned to that SDK build.
- **Clang Python bindings.** ROCm ships `libclang` but no Python bindings at the same revision. This package ships them as `rocm.bindings.clang`, copied from the same llvm-project revision as the `libclang` it loads.

## Background

### The package today

[hip-python](https://github.com/ROCm/hip-python) generates Python bindings from ROCm's C headers and publishes them as several wheels. One of them, `rocm-bindings-compiler`, contains:

| Module                           | Source in ROCm/llvm-project        | Kind                                        |
| :------------------------------- | :--------------------------------- | :------------------------------------------ |
| `rocm.bindings.amd_comgr`        | `amd/comgr/include/amd_comgr.h.in` | Generated from the header                   |
| `rocm.bindings.llvm.c.*`         | `llvm/include/llvm-c/`             | Generated, one module per header            |
| `rocm.bindings.clang` (`cindex`) | `clang/bindings/python/clang/`     | Upstream sources, plus a `libclang` locator |

numba-hip, the Numba target for HIP, uses `rocm.bindings.clang` to parse HIP device headers. The generator itself uses Clang's Python bindings to parse every ROCm header it binds.

### What ROCm ships

In the ROCm SDK wheels (checked on 10.2.0rc2):

- `rocm-sdk-core` ships `libamd_comgr.so`, `libLLVM.so` and `libclang.so`.
- `rocm-sdk-devel` ships the `amd_comgr`, `llvm-c` and `clang-c` headers.
- No wheel ships Clang's Python bindings.

The PyPI packages do not fill that gap:

- `clang` on PyPI is built from upstream release tags; its newest release is 21.1.7, while ROCm's compiler is LLVM 24.
- `libclang` on PyPI bundles its own `libclang.so`; its newest release is 18.1.1. The hip-python generator pins `libclang>=18,<19` today, so it parses LLVM 24 headers with a libclang that is six major versions older.
- The upstream `clang/bindings/python/pyproject.toml` derives its version from `llvmorg-*` tags, which ROCm/llvm-project's branches do not follow.

Clang's Python bindings are a `ctypes` wrapper whose enums and function list must match the `libclang` they load. A mismatch fails at runtime: for example, an older wrapper rejects cursor kinds that a newer `libclang` reports.

### TheRock's layering

TheRock orders its artifact groups by `artifact_group_deps` in `BUILD_TOPOLOGY.toml`:

- `compiler` (ROCm/llvm-project) depends only on `third-party-sysdeps`.
- `core-runtime`, `hip-runtime`, `profiler-core` and `core-amdsmi` (ROCm/rocm-systems) depend on the base groups and on `compiler`.
- `math-libs` (ROCm/rocm-libraries) depends on `hip-runtime`, `profiler-core` and `core-amdsmi`.
- `build_python_packages` builds the SDK wheels after all native stages.

### What the package depends on

- **At build time,** `rocm-bindings-compiler` needs `rocm-bindings-core`: its generated modules hold 33 `cimport rocm.bindings.util.loader` and 66 `cimport rocm.bindings.util.types`, and its `rocm.comgr` helpers import `rocm.bindings.util.paths`. [RFC0023](./RFC0023-HIP-Python-TheRock-Integration.md) places `rocm-bindings-core` in rocm-systems.
- **At run time,** numba-hip, which also moves to rocm-systems, needs both `rocm-bindings-hip` and `rocm-bindings-compiler`.

### Related decisions

- [RFC0019](./RFC0019-Custom-Python-Bindings-Layering.md) puts custom Python bindings at `bindings/python/<package-name>/` in rocm-libraries and rocm-systems. It lists generated bindings as a non-goal, but lets them use the same tree. It does not cover ROCm/llvm-project.
- [RFC0015](./RFC0015-Fortran-Bindings-Split.md) and its update [TheRock#9433](https://github.com/ROCm/TheRock/pull/9433) put generated Fortran bindings next to the headers they bind. rocm-systems checks and regenerates them with `fortran-bindings.yml`.
- [RFC0023](./RFC0023-HIP-Python-TheRock-Integration.md) moves the other hip-python packages to rocm-systems (`rocm-bindings-core`, `rocm-bindings-hip`, `rocm-bindings-systems`, `hip-python`, `hip-python-interop`, `numba-hip`) and rocm-libraries (`rocm-bindings-libraries`), and describes the build, versions and validation they share with this package.

## Design principles

RFC0019's principles apply unchanged: the binding is a canonical Python project (P1), builds on its component without being part of it (P2), loads only ROCm's native libraries (P3), sits next to its component (P4), and is released as tested (P5). Two follow from them for the compiler bindings:

**C1. Build-time dependencies point down TheRock's topology or stay inside one repository.** A binding never needs a package from a higher layer to build.

**C2. Clang's Python bindings come from the same revision as the `libclang` they load.** They are never taken from another LLVM release.

C1 is why P4 bends here: the headers are in ROCm/llvm-project, but the package that binds them builds on `rocm-bindings-core`, which is in rocm-systems.

## Non-goals

- The location of the other hip-python packages (see [RFC0023](./RFC0023-HIP-Python-TheRock-Integration.md)).
- Moving the generator. It stays in hip-python and is pinned by commit, as rocm-systems pins `rocm-fortran-generator`.
- Upstreaming anything to llvm.org. Upstream has no LLVM C API Python bindings, and comgr is AMD-only.
- Changing how the compiler or comgr build. The binding uses only their installed headers and libraries.
- Bindings in other languages.

## Proposal

### Layout and ownership

```text
rocm-systems/
  bindings/
    python/
      README.md                     # points to RFC0019, RFC0023 and this RFC
      rocm-bindings-core/           # RFC0023
      rocm-bindings-compiler/
        pyproject.toml
        build_metadata.py           # version and SDK pin, see RFC0023
        README.md
        CMakeLists.txt              # extension build against the installed ROCm
        cmake/                      # build helpers, copied from hip-python
        EXPORTED_FILES              # every exported file with its hash
        src/rocm/bindings/
          amd_comgr / cyamd_comgr   # generated, committed
          llvm/c/...                # generated, committed
          clang/                    # copied from clang/bindings/python, committed
```

- The directory name is the package's `pip install` name, as RFC0019 requires.
- The package is written by `hip-python-generate --export compiler=<rocm-systems>/bindings/python`. Every generated file carries the line `AUTO-GENERATED by the hip-python code generator. Do not edit by hand.`, and `EXPORTED_FILES` lists every exported file with its hash, so `--check-markers` flags hand edits and `--clean` removes exactly what was exported.
- Size, measured on the ROCm 10.2.0rc2 headers: 197 files totaling 6.5 MB, or 0.76 MB compressed with gzip. Of those, the comgr bindings are 5 files (0.7 MB) and the LLVM C API bindings 168 files (5.3 MB, one module per `llvm-c` header). The largest file is `llvm/c/core.pyx` at 1.0 MB.
- CODEOWNERS gives `bindings/python/rocm-bindings-compiler/` to the hip-python maintainers together with the comgr owners. TheRock maintainers own the packaging and validation workflows.

### Clang's Python bindings

The package ships `cindex.py`, `__init__.py` and `LICENSE.TXT` from `clang/bindings/python/clang/` as `rocm.bindings.clang`. They are committed, because rocm-systems has no llvm-project checkout to copy them from at build time. `cindex.py` gets two edits: the import of `clang.enumerations` points into the package, and a small locator is appended. If no path is configured, the locator finds `libclang` in the ROCm SDK wheels or in a ROCm install.

A comment next to the generated-file marker records the llvm-project commit the files were copied from. That commit is TheRock's `compiler/amd-llvm` pin, which is the revision the SDK's `libclang` is built from (C2). It also makes "already up to date" a cheap check for the workflows below.

The bindings are small and pure Python: `cindex.py` is 4554 lines (145.9 KB) and `__init__.py` 0.6 KB. With the locator (1.7 KB) and Clang's `LICENSE.TXT` (15.1 KB), the package carries 163 KB, or about 35 KB compressed with gzip. These are the ROCm 10.2 figures. The upstream directory also holds `tests/` (139.4 KB) and `examples/` (12.6 KB), which are not copied.

Shipping under `rocm.bindings.clang`, not as a top-level `clang` package, keeps it from colliding with the `clang` package on PyPI, which would load a different LLVM.

### Keeping the binding current

rocm-systems gets a reusable workflow `python-bindings.yml`, shared with the other HIP Python groups, and a caller `python-bindings-compiler.yml`, modeled on its `fortran-bindings.yml`. Two dispatches reach the caller:

```mermaid
flowchart LR
  llvmPush["llvm-project push to amd-staging on the watched paths"] -->|"llvm-headers-changed, sha"| wf["rocm-systems python-bindings-compiler.yml"]
  rockBump["TheRock push to main moving compiler/amd-llvm"] -->|"amd-llvm-pin-changed, sha"| wf
  wf -->|"report only"| report["job summary: generate and translate result"]
  wf -->|"regenerate at the pin"| pr["bot pull request in rocm-systems"]
```

- **`llvm-headers-changed`.** A workflow `notify-rocm-bindings.yml` in ROCm/llvm-project fires on pushes to `amd-staging` that touch `llvm/include/llvm-c/`, `clang/include/clang-c/`, `clang/bindings/python/clang/` or `amd/comgr/include/`, and sends the pushed commit and the changed paths. rocm-systems lays those headers over a nightly SDK, generates, translates with Cython, and reports the result in the job summary. It opens no pull request: a failure is the early warning that the next pin bump will break the binding.
- **`amd-llvm-pin-changed`.** A workflow in TheRock fires on pushes to `main` that move `compiler/amd-llvm`, and sends the new llvm-project commit. rocm-systems regenerates comgr and the LLVM C API bindings at that commit, refreshes the Clang files from it, and opens or updates the single bot pull request `python-bindings/regenerate-compiler`.
- **Daily schedule.** Regenerates at TheRock's current pin, in case a dispatch was missed. It does nothing when the committed Clang files already name that pin.
- **Pull requests** in rocm-systems that touch the package fail if it no longer generates or no longer translates with Cython. Drift against the committed binding is reported, not failed.
- **Generator.** The workflows check out hip-python's generator from `GENERATOR_REPO` (default `ROCm/hip-python`) at a pinned `GENERATOR_REF`, bumped on purpose, so that a generator change cannot fail unrelated pull requests. The steps live in hip-python's `ci/therock/regenerate_bindings.py`, so the workflow files stay thin and every step runs locally. `amd_comgr.h.in` is configured the same way the comgr build configures it.

The update follows TheRock's pin, not the `amd-staging` tip, because the bindings must match the `libclang` and `libLLVM` of the SDK they are built against. Pin bumps happen about weekly, so the bot pull request changes about as often. The cost of this placement is that a header change in llvm-project is reported right after it lands, not in the llvm-project pull request itself.

### Building

The package builds with `pip` from its directory, without the hip-python superbuild:

```sh
python -m pip install "rocm[devel]"
ROCM_SDK_VERSION="$(rocm-sdk version)" CMAKE_PREFIX_PATH="$(rocm-sdk path --cmake)" \
  python -m pip wheel ./bindings/python/rocm-bindings-compiler
```

- The build never runs the generator, so it needs neither `libclang` nor Clang's Python bindings at build time.
- `rocm-bindings-core` is a build requirement. Inside a rocm-systems checkout its sibling directory provides the `.pxd` files; an isolated build takes them from the installed wheel.
- It links nothing from ROCm at build time beyond what RFC0019 allows, and it bundles no ROCm library. In particular it never builds or ships its own `libLLVM`; it loads the one in `rocm-sdk-core`.
- Native extensions use the CPython Stable ABI from Python 3.12, with per-minor wheels below, following RFC0019's Python version policy.

### Versions and release

- **TheRock builds** follow [`versioning.md`](../packaging/versioning.md) for external Python packages: the binding version plus the SDK build as a local version label, for example `0.2.3+rocm10.2.0a20261231`, or `0.2.3+devrocm10.2.0.dev0-<sha>` for dev builds. The wheel pins `rocm==<SDK version>`, because comgr, LLVM and `libclang` are in `rocm-sdk-core`. Promotion to stable relaxes the pin as RFC0019 describes. RFC0023 describes the shared mechanism.
- **hip-python's own PyPI releases** keep their existing scheme (`<ROCm version>.<binding version>`, e.g. `10.2.0.0.2.3`) for as long as they continue, because PyPI already holds versions in that scheme and rejects local version labels.
- Job selection rebuilds the wheel when the binding changes. Because the bot pull request follows the `compiler/amd-llvm` pin, a pin bump reaches the wheel through that pull request. Nightly and prerelease builds always rebuild it, as RFC0019 requires.

### Validation

RFC0019's checks apply. In addition, the CPU checks import `rocm.bindings.clang` against the shipped `libclang` and parse a small HIP source, so a mismatch between the Clang bindings and `libclang` fails before publication.

## Rollout

1. Agree on this RFC with the rocm-systems maintainers, the comgr owners and the LLVM maintainers of ROCm/llvm-project.
1. Land the generator changes (`--export`, `ci/therock/`) in ROCm/hip-python.
1. Add `bindings/python/README.md` and the CODEOWNERS entry in rocm-systems.
1. Add the rocm-systems workflows, then the notify workflows in ROCm/llvm-project and TheRock.
1. Commit the generated package through the first bot pull request, and build it locally with `pip` against a nightly SDK.
1. Add the TheRock binding job behind the RFC0019 feature flag, off by default.
1. Switch numba-hip and hip-python's metapackage to the TheRock-built wheel. hip-python stops building `rocm-bindings-compiler` for TheRock; whether its PyPI releases continue is decided separately.

## Open questions

- **Notify workflow in llvm-project.** Whether the compiler team accepts `notify-rocm-bindings.yml` in ROCm/llvm-project, and which GitHub App may send dispatches from ROCm/llvm-project and TheRock to rocm-systems.
- **Co-ownership.** Whether the comgr owners co-own `bindings/python/rocm-bindings-compiler/` in rocm-systems.
- **Windows.** The Windows SDK has no shared LLVM library. Until it does, TheRock's Windows wheels bundle none, so the `llvm/c` modules raise on Windows; comgr and the Clang bindings work. Should the Windows SDK ship an LLVM DLL?

## Alternatives considered

**ROCm/llvm-project, under `amd/bindings/python/`.** All the headers and the Clang bindings live there, and a header change would be checked in its own pull request. It loses on layering: the package needs `rocm-bindings-core` from rocm-systems to build, and numba-hip in rocm-systems needs the package back at run time. That is a cycle across repositories whose build-time half points from the lowest layer of TheRock's topology up to rocm-systems, which breaks C1.

**Stay in the hip-python repository.** This is the separate bindings repository that RFC0019 rejected: binding updates land after the native change and are validated against past SDK builds.

**Track the `amd-staging` tip.** The bindings would follow every upstream merge, but they would no longer match the `libclang` and `libLLVM` of the SDK they are built against, which breaks C2.

**Upstream LLVM.** Upstream has no Python bindings for the LLVM C API, and comgr is not part of upstream.

**Ship Clang's Python bindings on their own, in the SDK or as a separate wheel.** That would satisfy C2 for `cindex`, but it leaves the comgr and LLVM C API bindings without a home. It also needs packaging that does not exist for the fork: the upstream `pyproject.toml` takes its version from `llvmorg-*` tags, which ROCm/llvm-project's branches do not follow, so a separate wheel needs its own project metadata, versioning and release job. In the SDK it would add a top-level `clang` package, which collides with the PyPI package of the same name. Shipping the files inside `rocm-bindings-compiler` reuses that package's metadata, versioning and release path. A separate package can follow if users outside hip-python ask for one.

**Use the PyPI `clang` or `libclang` packages.** Neither matches ROCm's LLVM, which breaks C2.

## Related documents

- [RFC0019: Custom Python Bindings: Layering, Packaging, and Validation](./RFC0019-Custom-Python-Bindings-Layering.md)
- [RFC0023: HIP Python Integration into TheRock](./RFC0023-HIP-Python-TheRock-Integration.md)
- [RFC0015: Distributing Fortran Bindings Across rocm-systems and rocm-libraries](./RFC0015-Fortran-Bindings-Split.md) and its update [TheRock#9433](https://github.com/ROCm/TheRock/pull/9433)
- [`versioning.md`](../packaging/versioning.md) and [`python_packaging.md`](../packaging/python_packaging.md)
- [hip-python](https://github.com/ROCm/hip-python)

## Revision history

- 2026-12-31: Initial draft, placing the bindings in ROCm/llvm-project (Dominic Etienne Charrier).
- 2026-12-31: Moved the bindings to rocm-systems, next to `rocm-bindings-core`: placement in llvm-project would need a rocm-systems package at build time. The Clang files are now committed and follow TheRock's `compiler/amd-llvm` pin; llvm-project pushes only trigger a report (Dominic Etienne Charrier).
