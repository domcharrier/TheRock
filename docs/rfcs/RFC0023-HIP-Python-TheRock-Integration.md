---
author: Dominic Etienne Charrier (domcharrier)
created: 2026-12-31
modified: 2026-12-31
status: draft
---

# HIP Python Integration into TheRock

This RFC describes how the HIP Python packages move into the ROCm super-repositories and how TheRock builds, versions, validates and releases them. It applies [RFC0019](./RFC0019-Custom-Python-Bindings-Layering.md) to bindings that are generated from ROCm's C headers, and answers RFC0019's open question on the import namespace. [RFC0020](./RFC0020-Compiler-Python-Bindings.md) covers one part in more depth: where the compiler bindings live and how they follow TheRock's LLVM pin.

## Summary

- **Where.** Three package groups move out of the hip-python repository into `bindings/python/<package>/`, as RFC0019 lays out: the systems group and the compiler bindings into rocm-systems, the math-library bindings into rocm-libraries.
- **Generated code is committed.** hip-python's generator writes the packages into the super-repositories with `hip-python-generate --export`. The output is committed, marked as generated, and refreshed by bot pull requests from header-watch workflows, as rocm-systems does for its Fortran bindings.
- **Headers must work from C.** The super-repository bindings never patch a header. A module whose header does not compile as C is left out and listed, and the header gets fixed where it lives.
- **TheRock builds each package with pip,** after the SDK wheels and against them, in dependency order. Wheels are Stable ABI from Python 3.12 with a per-minor wheel for 3.11, bundle no ROCm library, and pin the SDK they were built against.
- **PyPI releases stop.** A binding wheel matches one ROCm version, and TheRock's indexes already separate releases, prereleases, nightly and dev builds. The old PyPI releases are yanked, which keeps exact pins working.
- **The TheRock jobs mirror the Origami pilot** ([TheRock#10147](https://github.com/ROCm/TheRock/pull/10147)) in a separate workflow behind its own flag. This RFC lists what they share, so that merging them later into one table-driven bindings job is mechanical.

## Background

### HIP Python today

[hip-python](https://github.com/ROCm/hip-python) generates Cython bindings from ROCm's C headers and publishes them as these wheels:

| Package                   | Contents                                                          |
| :------------------------ | :---------------------------------------------------------------- |
| `rocm-bindings-core`      | Shared runtime: library loading, pointer types, library lookup    |
| `rocm-bindings-hip`       | HIP runtime and hipRTC                                            |
| `rocm-bindings-systems`   | rccl, roctx, hipFile, amd-smi                                     |
| `rocm-bindings-compiler`  | comgr, the LLVM C API, Clang's Python bindings (RFC0020)          |
| `rocm-bindings-libraries` | hipBLAS, hipBLASLt, hipFFT, hipRAND, hipSOLVER, hipSPARSE, others |
| `hip-python-interop`      | CUDA Python-compatible `cuda.*` modules over the HIP bindings     |
| `hip-python`              | Metapackage                                                       |
| `numba-hip`               | Numba target for HIP                                              |

The generator (`tools/hip-python-generate` and `tools/interfacegen`) parses each header with Clang's Python bindings and emits `.pyx`, `.pxd` and `.pyi` files. The extension modules open their native library at the first call, not at import and not through `NEEDED` entries, so a missing library fails that call with an error instead of failing the import.

hip-python releases to PyPI with versions `<ROCm version>.<binding version>`, for example `10.2.0.0.2.3`, from a CMake superbuild over all packages. Release branches in ROCm/hip-python carry the generated code for each ROCm version.

### Earlier proposal

[TheRock#5609](https://github.com/ROCm/TheRock/pull/5609) proposed building hip-python in TheRock through its superbuild, with staged wheels, and left open whether code generation runs automatically or by a developer. It was closed in favor of RFC0019, which puts custom bindings into the super-repositories as standalone pip projects. This RFC replaces #5609 for HIP Python.

### TheRock's layering

TheRock orders its artifact groups by `artifact_group_deps` in `BUILD_TOPOLOGY.toml`: `compiler` (ROCm/llvm-project) depends only on `third-party-sysdeps`; `core-runtime`, `hip-runtime`, `profiler-core` and `core-amdsmi` (rocm-systems) depend on the base groups and `compiler`; `math-libs` (rocm-libraries) depends on `hip-runtime`, `profiler-core` and `core-amdsmi`. `build_python_packages` builds the SDK wheels after all native stages.

The HIP Python packages depend on each other at build time through Cython `cimport`s: every binding package builds on `rocm-bindings-core`, and `rocm-bindings-libraries` and `hip-python-interop` also build on `rocm-bindings-hip`.

## Design principles

RFC0019's principles apply unchanged: canonical Python projects (P1), built on their component without being part of it (P2), loading only ROCm's native libraries (P3), next to their component (P4), released as tested (P5). In addition:

- **Generated code is reviewed like source.** It is committed, and every change to it arrives as a pull request.
- **Build-time dependencies point down TheRock's topology** or stay inside one repository.
- **A wheel matches the SDK it was built against,** by version label and by an exact SDK pin until promotion.
- **The generator is public and pinned.** The super-repository workflows run a fixed commit of public ROCm/hip-python.

## Non-goals

- Changing the generated API. The packages keep their module names and contents.
- Deleting hip-python's past PyPI releases. They stay installable by exact version (see [PyPI](#pypi)).
- Device code. The bindings ship none, so they need no per-architecture wheels.
- Bindings that are written by hand. RFC0019 covers those.

## Proposal

### Placement

| Group       | Packages                                                                                                            | Destination                       |
| :---------- | :------------------------------------------------------------------------------------------------------------------ | :-------------------------------- |
| `systems`   | `rocm-bindings-core`, `rocm-bindings-hip`, `rocm-bindings-systems`, `hip-python`, `hip-python-interop`, `numba-hip` | `rocm-systems/bindings/python/`   |
| `compiler`  | `rocm-bindings-compiler`                                                                                            | `rocm-systems/bindings/python/`   |
| `libraries` | `rocm-bindings-libraries`                                                                                           | `rocm-libraries/bindings/python/` |

- Each package sits at `bindings/python/<package>/`, its `pip install` name, as RFC0019 requires.
- `rocm-bindings-core` goes to rocm-systems with the HIP bindings it serves. rocm-libraries then builds against core and hip, which points down the topology as `math-libs` depending on `hip-runtime` does.
- The compiler bindings bind headers from ROCm/llvm-project but go to rocm-systems; [RFC0020](./RFC0020-Compiler-Python-Bindings.md) gives the reasons.
- Measured on the ROCm 10.2.0rc2 headers: rocm-systems carries 407 files, 24 MB (2.6 MB with gzip), and rocm-libraries 38 files, 23 MB (1.1 MB with gzip).
- CODEOWNERS gives each package to the hip-python maintainers together with the owners of the component it binds.

### Code generation model

- `hip-python-generate --export GROUP=DIR` writes a group's packages into `DIR` as standalone pip projects. The destination is always an argument, never a path inside the generator.
- Every generated file carries the line `AUTO-GENERATED by the hip-python code generator. Do not edit by hand.`, and each package has an `EXPORTED_FILES` list of every exported file with its hash. `--check-markers` flags hand edits and stray files; `--clean` removes exactly what was exported.
- The workflows pin the generator by `GENERATOR_REF`, a commit in public ROCm/hip-python, and bump it on purpose. This settles #5609's open question: regeneration is automatic, and its result is reviewed as a pull request.
- The pip builds never run the generator, so they need neither libclang nor Clang's Python bindings.

### Keeping the bindings current

A reusable `python-bindings.yml` in each super-repository, with callers `python-bindings-systems.yml` and `python-bindings-compiler.yml` in rocm-systems and `python-bindings-libraries.yml` in rocm-libraries, modeled on rocm-systems' `fortran-bindings.yml`:

- **Pull requests** that touch a group's headers or bindings fail if generation or Cython translation fails. Drift against the committed bindings is reported, not failed.
- **Headers.** The workflow installs a nightly ROCm SDK and lays the pull request's header directories over a copy of its include tree. Only directories the SDK already ships are replaced, so headers that a CMake configure step writes, such as `hip_version.h`, still come from the SDK.
- **Daily schedule and manual dispatch** regenerate and open or update one bot pull request per group.
- **Compiler group.** A push to ROCm/llvm-project `amd-staging` that touches a bound header runs a report-only check, and a TheRock push that moves `compiler/amd-llvm` regenerates at the new pin and opens the bot pull request (RFC0020).
- The steps live in hip-python's `ci/therock/regenerate_bindings.py`, so the workflow files stay thin and every step runs locally.

### Headers must work from C

The Cython-generated C files include the public headers, so every bound header must compile in a C translation unit. The super-repository bindings never patch a header to make it do so:

- The export compiles each bound header alone with `cc -std=gnu17 -fsyntax-only -x c` and treats libclang errors as fatal.
- A module whose header fails is left out. It is listed with its header and the compiler error in the package's committed `UNAVAILABLE_MODULES.md`, and the run fails. The bot pull request still carries the other modules.
- Against the ROCm 10.2 SDK, three modules are left out of `rocm-bindings-libraries`:
  - `hipblaslt/hipblaslt.h` includes C++ standard headers; rocm-libraries' `develop` already guards them;
  - `hipsparselt/hipsparselt.h` reaches `<climits>` in HIP's `amd_hip_bf16.h` through `<hip/hip_fp8.h>`, which rocm-systems' `develop` already fixes, and uses `alignas` without `<stdalign.h>`;
  - `hipdnn/backend/hipdnn_backend.h` includes `HipdnnBackendPluginLoadingMode.h` and `HipdnnBackendPluginUnloadingMode.h`, which declare `constexpr` variables.
- Fixes for those headers go to their owners. Two small rocm-libraries changes cover hipSPARSELt and hipDNN; with them and both repositories' `develop` headers, every libraries module generates. Once a fix reaches the SDK, its module comes back with the next regeneration, with no change on the bindings side. The rocm-libraries check stays non-required until then.
- hip-python's own superbuild keeps its header workarounds, as a stated exception, until its last PyPI release.

### Building in TheRock

Binding jobs run after `build_python_packages`, from the super-repository revisions in the SDK's source manifest, in this order:

1. `rocm-bindings-core`;
1. `rocm-bindings-hip`, `rocm-bindings-systems` and `rocm-bindings-compiler`;
1. `rocm-bindings-libraries`, `hip-python-interop`, `hip-python` and `numba-hip`.

Each package builds with pip from its directory:

```sh
python -m pip install "rocm[libraries,devel]"
ROCM_SDK_VERSION="$(rocm-sdk version)" ROCM_SDK_TARGETS="gfx942,gfx950" \
  CMAKE_PREFIX_PATH="$(rocm-sdk path --cmake)" \
  python -m pip wheel ./bindings/python/rocm-bindings-hip
```

- No superbuild, no code generation, and no ROCm library inside a wheel. The extensions find ROCm at their first call through `rocm_sdk`, so they have no ROCm `NEEDED` entries and only `$ORIGIN`-relative RPATHs (RFC0019 P3).
- Sibling bindings are build requirements. In a super-repository checkout the sibling directories provide the `.pxd` files; an isolated build takes them from the installed wheels.
- Wheels are `cp312-abi3`, plus a `cp311` wheel, and require Python 3.11 or later, following RFC0019's Python version policy.
- hip-python's `ci/therock/build_binding_wheel.py` runs one build against the installed SDK, after `python -m pip install -r ci/therock/requirements.txt "rocm[libraries,devel]==<sdk>"`. Like Origami's `build_origami_wheel.py`, it is Python, so the same script runs on Linux and Windows, and its own dependencies are in a requirements file, as Origami's are in `build_tools/packaging/python/requirements.txt`. That file also pins CMake (`>=3.26,<4.5`) and Ninja (`>=1.13.2`), because the build runs without isolation and scikit-build-core takes the interpreter's own copies before whatever is on `PATH`.
- Linux wheels are built in TheRock's manylinux image, with one venv each from `/opt/python/cp312-cp312` (the `cp312-abi3` wheel) and `/opt/python/cp311-cp311` (the `cp311` wheel). Windows runners get the same two versions from setup-python.
- The jobs are gated by a feature flag, off by default, as RFC0019 asks.

### Wheel repair

On Linux each wheel goes through `auditwheel repair --plat manylinux_2_28_x86_64 --exclude '*'`, followed by checks that it has no `.libs` directory, no shared library besides its own extension modules, and no ROCm library in any `NEEDED` entry (hip-python's `ci/therock/repair_wheel.py`). A Windows wheel keeps `win_amd64`; the script rejects it if it contains any `.dll`, `.so` or `.dylib`, or if a `.pyd` imports a ROCm DLL. LIEF reads the linked libraries of ELF and PE modules alike.

- `--exclude '*'` grafts nothing, which RFC0019 requires, while auditwheel still checks glibc and libstdc++ symbol versions.
- TheRock wheels and hip-python's PyPI wheels get the same platform tag. `manylinux_2_28` is the floor hip-python's PyPI wheels and TheRock's JAX wheels already use.
- Unlike the torch and Origami wheels, which ship as `linux_x86_64`, the bindings get a manylinux tag. This RFC offers the pattern to other bindings.
- Pure-Python and Windows wheels are not repaired.

### Versions

Each exported package carries `build_metadata.py`, a scikit-build-core metadata provider like Origami's. It reads only `ROCM_SDK_VERSION` and `ROCM_SDK_TARGETS`:

- **Version:** the binding version plus TheRock's local label, following [`versioning.md`](../packaging/versioning.md): `0.2.3+rocm10.2.0`, `+rocm10.2.0rc2`, `+rocm10.2.0a20261231`, or `+devrocm10.2.0.dev0-<sha>` for dev builds.
- **SDK pin:** `rocm==<sdk>` for core, hip and compiler, whose libraries are in `rocm-sdk-core`; `rocm[libraries]==<sdk>` for systems (rccl) and libraries. Pins between bindings are compatible ranges without a local label (`rocm-bindings-core~=0.2.3`); the shared SDK pin keeps a set coherent.
- **Device extras:** `rocm-bindings-libraries` has one `device-<gfx>` extra per target, forwarding to `rocm[device-<gfx>]==<sdk>`.
- **Initializer:** each native package installs `rocm/bindings/_rocm_init_<name>.py`. Before the first library load, the shared runtime runs every installed initializer, which calls `rocm_sdk.initialize_process(preload_shortnames=[...], check_version="<sdk>", fail_on_version_mismatch=True)`.
- Without `ROCM_SDK_VERSION` the package has its plain binding version. hip-python's superbuild refuses `ROCM_SDK_VERSION`, so a PyPI version like `10.2.0.0.2.3` never gets a local label.

### PyPI

hip-python's PyPI releases stop once TheRock publishes the bindings. Each binding wheel matches one ROCm version's headers and libraries, and TheRock keeps separate indexes for releases, prereleases, nightly builds and dev builds; one PyPI project cannot serve all of them. The PyPI versions stay at `<ROCm version>.<binding version>`, the newest being `10.0.0.0.1.2`.

Those versions sort above `0.2.3+rocm10.2.0`. An install that sees only a TheRock index, as TheRock documents with `--index-url`, is not affected. An install that also sees PyPI, for example through `--extra-index-url`, takes PyPI's `10.0.0.0.1.2` for an unpinned requirement, without an SDK pin; this was reproduced on 10.2.0.

- **Yank the PyPI releases** of `hip-python`, `hip-python-interop`, `rocm-bindings-*` and `numba-hip` after the last one. pip skips a yanked version unless a requirement pins it with `==`, so existing pins keep working.
- **No version epoch.** `1!0.2.3+rocm10.2.0` would also sort above PyPI's versions, but every requirement, pin and wheel file name would then carry `1!`, for good.
- The exported numba-hip requires `~=0.2.3` instead of its PyPI floor `>=7.2.3`, which PyPI's versions do not meet.

### Validation and release

- **CPU checks** before publication, as RFC0019 lists, including an import with `LD_LIBRARY_PATH` and `LD_PRELOAD` unset, and a fresh environment that resolves the pinned SDK.
- **GPU tests** from hip-python's suites for core, hip, hip-python and numba-hip gate promotion to stable. numba-hip exercises the committed Clang bindings against the SDK's `libclang`.
- **Promotion** relaxes the SDK pin to `~=X.Y.Z` and the initializer's version check to `X.Y.*`, as for torch and Origami.
- **Publication** goes to `whl-next` only at first, as torch does, because of the `+rocm10` versus `+rocm7` ordering ([TheRock#7183](https://github.com/ROCm/TheRock/issues/7183)), and is routed by `rocm_whl_next_ownership.yaml`.

### Relation to the Origami pilot and PyTorch

[TheRock#10147](https://github.com/ROCm/TheRock/pull/10147) integrates Origami's binding, the RFC0019 pilot. This RFC proposes a separate workflow, `build_python_hip_python_packages.yml`, behind its own flag `HIP_PYTHON_BINDINGS`, off by default. It is modeled on #10147 and does not change it. The two are meant to merge into one table-driven bindings job later, so here is what they share:

| Aspect      | Origami (#10147)                                                    | HIP Python (this RFC)                                 |
| :---------- | :------------------------------------------------------------------ | :---------------------------------------------------- |
| Inputs      | `ROCM_SDK_VERSION`, `ROCM_SDK_TARGETS`                              | the same                                              |
| Metadata    | `build_metadata.py` provider: version, exact SDK pin, device extras | the same                                              |
| Initializer | `origami/_rocm_init.py`                                             | `rocm/bindings/_rocm_init_<name>.py`, one per package |
| SDK         | from the run's package index                                        | the same                                              |
| Sources     | the super-repository revision in the SDK manifest                   | the same, two super-repositories                      |
| Provenance  | source manifest and wheel digest                                    | the same                                              |
| Gates       | CPU validation, run-bucket upload, GPU tests and receipts           | the same                                              |
| Flag        | `ORIGAMI_PYTHON_BINDINGS` in `FLAGS.cmake`                          | `HIP_PYTHON_BINDINGS`                                 |
| Python      | 3.11 and 3.12 Stable ABI                                            | the same                                              |

What differs, and why:

- **Several packages,** built in dependency order, instead of one.
- **Two super-repositories** instead of one.
- **Runtime loading.** The extensions open ROCm at their first call and have no `NEEDED` entries; Origami's nanobind extension links `liborigami`.
- **Committed generated sources** and the bot pull request flow.
- **The compiler dispatches** from ROCm/llvm-project and TheRock (RFC0020).
- **Platform tag.** `manylinux_2_28` alone through `auditwheel --exclude '*' --only-plat`, where Origami ships `linux_x86_64`. Without `--only-plat`, auditwheel adds older tags such as `manylinux1`, judged from the wheel's own symbols rather than the ROCm libraries it loads.
- **Initializer path.** Several hip-python wheels install into the shared `rocm.bindings` namespace, so one fixed `_rocm_init.py` per import package would collide; each package names its own.

From PyPI's integration, the bindings take the floating promotion policy, `rocm_whl_next_ownership.yaml` and `whl-next`-only publication. They need no device wheels, because they ship no device code.

### Gaps in TheRock's release tooling

- `promote_packages.py` floats the SDK pin for torch packages and, with #10147, for the packages in `BINDING_IMPORT_PACKAGES`, rewriting `<import package>/_rocm_init.py`. The HIP Python initializers live at `rocm/bindings/_rocm_init_<name>.py`, so the table needs a path per package.
- `promote_packages.py` and the upload tooling treat every wheel whose name starts with `rocm` as an SDK package. `rocm-bindings-*` needs to be recognized as a binding first.
- `build_topology.py` needs a mapping from `bindings/python/<package>` to the binding jobs, and rocm-libraries' TheRock CI path filters need `bindings/python/**`.
- `whl-next` mirrors dependencies such as `numpy`, but not `numba` or `llvmlite`, so numba-hip does not install from it with `--index-url` alone.

### Windows

- The bindings are generated on Linux only. Windows builds the same committed sources with the same API surface; each API's documentation says where it is supported.
- The Windows SDK lacks several libraries (rccl, hipFile, roctx, rocprofiler-sdk, amd-smi, hipSPARSELt). Their modules still import, and their first call raises an error that names the library and the platform. No module is left out of the Windows wheels.
- The Windows SDK has no shared LLVM library, and TheRock's wheels bundle none, so the `llvm/c` modules raise on Windows; comgr and the Clang bindings work.
- The Windows job activates MSVC with `ilammy/msvc-dev-cmd`, as TheRock's other Windows builds do, and takes CMake and Ninja from the requirements file instead of Chocolatey. The build script selects Ninja, where scikit-build-core would default to the Visual Studio generator, and stops early when `cl.exe` is not on `PATH`.
- The Windows job runs after `build_windows_python_packages`, with the same inputs. Windows GPU tests run where TheRock has Windows GPU runners, as for torch.
- These builds are not verified yet.

### Import namespace

RFC0019 leaves open whether custom bindings use their own top-level packages or the shared `rocm.*` namespace. hip-python keeps:

- `rocm.bindings.*` for every generated binding. `rocm` and `rocm.bindings` are namespace packages without `__init__.py`, so several wheels install into them;
- the top-level `hip` and `cuda` (interop) packages and `numba_hip`, as today.

hip-python claims nothing else under `rocm.*` and stays clear of `rocm_sdk`. Other custom bindings, like Origami, keep their own top-level packages.

## Rollout

1. Land the generator changes (`--export`, `ci/therock/`) in public ROCm/hip-python.
1. Add `bindings/python/README.md` and the CODEOWNERS entries in rocm-systems and rocm-libraries.
1. Add the header-watch workflows, then let the first bot pull requests commit the packages. The rocm-libraries check stays non-required while modules are left out.
1. Add the TheRock binding jobs behind `HIP_PYTHON_BINDINGS`, off by default, with the release-tooling gaps above.
1. Switch the published wheels to TheRock's builds.

## Stakeholders

Agreement is needed from the hip-python maintainers; the rocm-systems and rocm-libraries maintainers and the owners of the bound components; the compiler team for RFC0020; and TheRock build, CI and release.

## Open questions

- **Windows LLVM.** Should the Windows SDK ship a shared LLVM library?
- **Release tooling.** How TheRock classifies binding wheels and floats their pins (see [Gaps](#gaps-in-therocks-release-tooling)).
- **GitHub App.** Which App sends the compiler dispatches and opens the bot pull requests.
- **Co-ownership.** How CODEOWNERS splits each package between the hip-python maintainers and the component owners.

## Alternatives considered

**#5609's superbuild with staged wheels.** It needs the whole superbuild in TheRock and builds every package together. RFC0019 builds each binding with pip from its own directory, one job per package and ABI tag.

**Generating inside the pip build.** Every build would need libclang, Clang's Python bindings and the generator, and the built code would not be the reviewed code.

**A separate bindings repository,** which RFC0019 rejects: binding updates land after the native change and are validated against past SDK builds.

**Patching headers in the export.** It hides header defects from their owners, and the patched copies drift from the headers ROCm ships.

**Tracking the `amd-staging` tip for the compiler bindings.** They would no longer match the `libclang` and `libLLVM` of the SDK they are built against (RFC0020).

## Related documents

- [RFC0019: Custom Python Bindings: Layering, Packaging, and Validation](./RFC0019-Custom-Python-Bindings-Layering.md)
- [RFC0020: Python Bindings for the ROCm Compiler](./RFC0020-Compiler-Python-Bindings.md)
- [RFC0015: Distributing Fortran Bindings Across rocm-systems and rocm-libraries](./RFC0015-Fortran-Bindings-Split.md) and its update [TheRock#9433](https://github.com/ROCm/TheRock/pull/9433)
- [TheRock#5609](https://github.com/ROCm/TheRock/pull/5609) and [TheRock#10147](https://github.com/ROCm/TheRock/pull/10147)
- [`versioning.md`](../packaging/versioning.md) and [`python_packaging.md`](../packaging/python_packaging.md)
- [hip-python](https://github.com/ROCm/hip-python)

## Revision history

- 2026-12-31: Initial draft (Dominic Etienne Charrier).
