---
author: Dominic Etienne Charrier (domcharrier)
created: 2026-12-31
modified: 2026-12-31
status: draft
---

# Python bindings for the ROCm compiler in ROCm/llvm-project

This RFC decides where the Python bindings for the ROCm compiler live, how they track their headers, and how TheRock builds and ships them. These bindings cover the Code Object Manager (comgr), the LLVM C API, and Clang's Python bindings. It applies [RFC0019](./RFC0019-Custom-Python-Bindings-Layering.md) to ROCm/llvm-project, which RFC0019 does not cover.

## Summary

- **Where.** The `rocm-bindings-compiler` package moves from the hip-python repository to `amd/bindings/python/rocm-bindings-compiler/` in ROCm/llvm-project, next to `amd/comgr` and `amd/hipcc`. Every header it binds, and the Clang bindings it ships, already live in that repository.
- **What it is.** A canonical Python project, as RFC0019 defines one. It holds generated Cython bindings for comgr and the LLVM C API, plus Clang's `clang/bindings/python` package, built against the installed ROCm. It builds with `pip`; it is not part of the LLVM build.
- **How it stays current.** The generated sources are committed. A workflow in ROCm/llvm-project checks every pull request that touches a bound header, and regenerates the binding in a bot pull request, as rocm-systems does today for its Fortran bindings.
- **How it ships.** TheRock builds, validates and publishes it as RFC0019 describes for any binding: after the SDK wheels, from the same revision, pinned to that SDK build.
- **Clang Python bindings.** ROCm ships `libclang` but no Python bindings at the same revision. This package ships them as `rocm.bindings.clang`, built from the same revision as the `libclang` it loads.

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

### ROCm/llvm-project

- The default branch is `amd-staging`, which merges upstream LLVM regularly.
- AMD-only components live under `amd/` (`comgr`, `device-libs`, `hipcc`, `hipify`, `docs`, `tools`), each with its own CODEOWNERS entry. Upstream merges do not touch `amd/`.
- The repository already runs TheRock's CI workflows (`multi_arch_ci*.yml`).
- TheRock builds the compiler, including comgr (`compiler/amd-llvm/amd/comgr`), from the `compiler/amd-llvm` submodule.

### Related decisions

- [RFC0019](./RFC0019-Custom-Python-Bindings-Layering.md) puts custom Python bindings at `bindings/python/<package-name>/` in rocm-libraries and rocm-systems. It lists generated bindings as a non-goal, but lets them use the same tree. It does not cover ROCm/llvm-project.
- [RFC0015](./RFC0015-Fortran-Bindings-Split.md) and its update [TheRock#9433](https://github.com/ROCm/TheRock/pull/9433) put generated Fortran bindings next to the headers they bind. rocm-systems checks and regenerates them with `fortran-bindings.yml`.
- [TheRock#5609](https://github.com/ROCm/TheRock/pull/5609), an earlier RFC for integrating hip-python into TheRock, was closed in favor of RFC0019.
- The other hip-python wheels move to rocm-systems (`rocm-bindings-core`, `rocm-bindings-hip`, `rocm-bindings-systems`, `hip-python`, `hip-python-interop`, `numba-hip`) and rocm-libraries (`rocm-bindings-libraries`), following RFC0019. That move is outside this RFC.

## Design principles

RFC0019's principles apply unchanged: the binding is a canonical Python project (P1), builds on its component without being part of it (P2), loads only ROCm's native libraries (P3), sits next to its component (P4), and is released as tested (P5). Two follow from them for this repository:

**C1. A header change and its binding update are visible in the same repository.** A pull request that changes a bound header learns in its own CI whether the binding still generates and compiles.

**C2. Clang's Python bindings come from the same revision as the `libclang` they load.** They are never taken from another LLVM release.

## Non-goals

- The location of the other hip-python packages (see [Related decisions](#related-decisions)).
- Moving the generator. It stays in hip-python and is pinned by commit, as rocm-systems pins `rocm-fortran-generator`.
- Upstreaming anything to llvm.org. Upstream has no LLVM C API Python bindings, and comgr is AMD-only.
- Changing how the compiler or comgr build. The binding uses only their installed headers and libraries.
- Bindings in other languages.

## Proposal

### Layout and ownership

```text
llvm-project/
  amd/
    comgr/
    hipcc/
    bindings/
      python/
        README.md                     # points to this RFC and RFC0019
        rocm-bindings-compiler/
          pyproject.toml
          README.md
          CMakeLists.txt              # extension build against the installed ROCm
          cmake/                      # build helpers, copied from hip-python
          src/rocm/bindings/
            amd_comgr / cyamd_comgr   # generated, committed
            llvm/c/...                # generated, committed
            clang/                    # staged from clang/bindings/python at build time
          tests/
```

- The directory name is the package's `pip install` name, as RFC0019 requires.
- `amd/bindings/` follows the repository's rule that AMD-only code lives under `amd/`, so upstream merges never conflict with it.
- Every generated file carries the line `AUTO-GENERATED by the hip-python code generator. Do not edit by hand.` The generator's `--clean` mode removes exactly those files, and its `--check-markers` mode flags generated files without the line.
- Size, measured on the ROCm 10.2.0rc2 headers: 177 generated files totaling 6.0 MB, or 0.6 MB compressed with gzip. Of those, the comgr bindings are 5 files (0.7 MB) and the LLVM C API bindings 168 files (5.3 MB, one module per `llvm-c` header). By type: 66 `.pyx`, 71 `.pxd` and 38 `.pyi`, plus 2 generated CMake lists. The largest file is `llvm/c/core.pyx` at 1.0 MB. Clang's Python bindings add nothing, because they are not committed (see below).
- CODEOWNERS gives `amd/bindings/python/` to the comgr owners together with the hip-python maintainers. TheRock maintainers own the packaging and validation workflows.

### Clang's Python bindings

The package ships `clang/bindings/python/clang/` from its own checkout as `rocm.bindings.clang`, with a small locator appended. If no path is configured, the locator finds `libclang` in the ROCm SDK wheels or in a ROCm install. The sources are copied at build time, not committed a second time, so they always match the checkout (C2).

The bindings are small and pure Python. `clang/bindings/python/clang/` holds two files: `cindex.py`, 4554 lines (145.9 KB), and `__init__.py` (0.6 KB). With the locator (1.7 KB) and Clang's `LICENSE.TXT` (15.1 KB), the wheel ships 163.3 KB, or about 35 KB compressed with gzip. These are the ROCm 10.2 figures. The upstream directory also holds `tests/` (139.4 KB) and `examples/` (12.6 KB), which the wheel leaves out.

Shipping under `rocm.bindings.clang`, not as a top-level `clang` package, keeps it from colliding with the `clang` package on PyPI, which would load a different LLVM.

### Keeping the binding current

A reusable workflow `python-bindings.yml` plus a caller `python-bindings-compiler.yml`, modeled on rocm-systems' `fortran-bindings.yml`:

- **Triggers:** pull requests that touch `amd/comgr/include/**`, `llvm/include/llvm-c/**`, `clang/include/clang-c/**`, `clang/bindings/python/clang/**` or `amd/bindings/python/**`; a daily schedule; manual dispatch.
- **Inputs:** the hip-python generator at a pinned commit (`GENERATOR_REF`), bumped on purpose, so that a generator change cannot fail unrelated header pull requests. The headers come from the checkout. `amd_comgr.h.in` is configured the same way the comgr build configures it.
- **Pull requests:** fail if the binding no longer generates or no longer translates with Cython. Drift against the committed binding is reported, not failed.
- **Schedule and dispatch:** regenerate from `amd-staging` and open or update one bot pull request, as `fortran-bindings.yml` does.

`llvm-c` changes with upstream merges, so the bot pull request is expected to change more often than the bindings in rocm-systems or rocm-libraries.

### Building

The package builds with `pip` from its directory, without the hip-python superbuild:

```sh
python -m pip install "rocm[devel]"
ROCM_SDK_VERSION="$(rocm-sdk version)" CMAKE_PREFIX_PATH="$(rocm-sdk path --cmake)" \
  python -m pip install ./amd/bindings/python/rocm-bindings-compiler
```

- The build never runs the generator, so it needs neither `libclang` nor Clang's Python bindings at build time.
- It links nothing from ROCm at build time beyond what RFC0019 allows, and it bundles no ROCm library. In particular it never builds or ships its own `libLLVM`; it loads the one in `rocm-sdk-core`.
- Native extensions use the CPython Stable ABI, following RFC0019's Python version policy.

### Versions and release

- **TheRock builds** follow [`versioning.md`](../packaging/versioning.md) for external Python packages: the binding version plus the SDK build as a local version label, for example `0.2.3+rocm10.2.0a20261231`, or `0.2.3+devrocm10.2.0.dev0-<sha>` for dev builds. The wheel pins `rocm==<SDK version>`, because comgr, LLVM and `libclang` are in `rocm-sdk-core`. Promotion to stable relaxes the pin as RFC0019 describes.
- **hip-python's own PyPI releases** keep their existing scheme (`<ROCm version>.<binding version>`, e.g. `10.2.0.0.2.3`) for as long as they continue, because PyPI already holds versions in that scheme and rejects local version labels.
- Job selection rebuilds the wheel when the `compiler/amd-llvm` submodule or the binding changes. Nightly and prerelease builds always rebuild it, as RFC0019 requires.

### Validation

RFC0019's checks apply. In addition, the CPU checks import `rocm.bindings.clang` against the shipped `libclang` and parse a small HIP source, so a mismatch between the Clang bindings and `libclang` fails before publication.

## Rollout

1. Agree on this RFC with the comgr owners and the LLVM maintainers of ROCm/llvm-project.
1. Add `amd/bindings/python/README.md` and the CODEOWNERS entry.
1. Add the workflows. As long as the package is not committed yet, they only check that the headers still generate, as `fortran-bindings.yml` does for a library without a committed binding.
1. Commit the generated package through the first bot pull request, and build it locally with `pip` against a nightly SDK.
1. Add the TheRock binding job behind the RFC0019 feature flag, off by default.
1. Switch numba-hip and hip-python's metapackage to the TheRock-built wheel. hip-python stops building `rocm-bindings-compiler` for TheRock; whether its PyPI releases continue is decided separately.

## Open questions

- **Acceptance under `amd/`.** Whether the compiler team accepts a Python project under `amd/`, and whether `amd/bindings/` or a repository-root `bindings/` (as in rocm-systems and rocm-libraries) is preferred.
- **Branches.** Whether the binding lives on `amd-staging` only, or also on release branches.
- **CI filters.** Whether the existing CI path filters need an exclusion, so that a change confined to `amd/bindings/python/` does not start a full compiler build.
- **Bot pull requests.** Which GitHub App opens the regeneration pull requests in ROCm/llvm-project.

## Alternatives considered

**rocm-systems, next to the other hip-python packages.** The headers would come from the `compiler/amd-llvm` revision TheRock pins. A header change in ROCm/llvm-project would surface only after the next submodule bump, in another repository, which breaks C1 and RFC0019's P4.

**Stay in the hip-python repository.** This is the separate bindings repository that RFC0019 rejected: binding updates land after the native change and are validated against past SDK builds.

**Upstream LLVM.** Upstream has no Python bindings for the LLVM C API, and comgr is not part of upstream.

**Ship Clang's Python bindings on their own, in the SDK or as a separate wheel.** That would satisfy C2 for `cindex`, but it leaves the comgr and LLVM C API bindings without a home. It also needs packaging that does not exist for the fork: the upstream `pyproject.toml` takes its version from `llvmorg-*` tags, which ROCm/llvm-project's branches do not follow, so a separate wheel needs its own project metadata, versioning and release job. In the SDK it would add a top-level `clang` package, which collides with the PyPI package of the same name. Shipping the two files inside `rocm-bindings-compiler` reuses that package's metadata, versioning and release path. A separate package can follow if users outside hip-python ask for one.

**Use the PyPI `clang` or `libclang` packages.** Neither matches ROCm's LLVM, which breaks C2.

## Related documents

- [RFC0019: Custom Python Bindings: Layering, Packaging, and Validation](./RFC0019-Custom-Python-Bindings-Layering.md)
- [RFC0015: Distributing Fortran Bindings Across rocm-systems and rocm-libraries](./RFC0015-Fortran-Bindings-Split.md) and its update [TheRock#9433](https://github.com/ROCm/TheRock/pull/9433)
- [`versioning.md`](../packaging/versioning.md) and [`python_packaging.md`](../packaging/python_packaging.md)
- [hip-python](https://github.com/ROCm/hip-python)

## Revision history

- 2026-12-31: Initial draft (Dominic Etienne Charrier).
