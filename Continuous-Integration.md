GitHub Actions is used to perform continuous integration for the mle-core-mlert project.

See https://github.com/magic-lantern-studio/mle-core-mlert/actions.

The Runtime Engine is built on Linux as three libraries from the same common sources: rehearsal, runtime and inventor.

## Continuous Integration Build (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Continuous Integration Build (Ubuntu 24.04)"></a>

Workflow: [continuous-integration-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/.github/workflows/continuous-integration-ubuntu-24.04.yml)

Runs on every push to `master`, and can also be started manually. It builds the Release and Debug configurations:

1. It downloads the latest `mle-core-dpp-ubuntu-24.04-<type>` artifact into `$MLE_ROOT`. It contains the mle-core-dpp, mle-core-dwp, mle-core-math and mle-core-util libraries and headers.
2. It builds and installs the rehearsal, runtime and inventor libraries with CMake, into `lib/<flavor>`. The GTK runtime is not built, as Ubuntu 24.04 does not provide what it needs.
3. It uploads `$MLE_ROOT` as the artifact `mle-core-mlert-ubuntu-24.04-<type>`.

## Continuous Integration Build (Windows, Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Continuous Integration Build (Windows, Visual Studio 2022)"></a>

Workflow: [continuous-integration-windows-msvc17.yml](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/.github/workflows/continuous-integration-windows-msvc17.yml)

Runs on every push to `master`, and can also be started manually. It builds the Release and Debug x64 configurations:

1. It downloads the latest `mle-core-dpp-windows-<type>` artifact into `%MLE_ROOT%`. It contains the mle-core-dpp, mle-core-dwp, mle-core-math and mle-core-util libraries and headers, with the DLL libraries of mlutil and DWP that the rehearsal DLL links.
2. It builds `mlert\win32\build\msvc17\mlert.sln` with msbuild: the runtime library, the rehearsal DLL, the rehearsal library of the tools and the installer package.
3. It uploads `%MLE_ROOT%` as the artifact `mle-core-mlert-windows-<type>`.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

Workflow: [unit-tests-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/.github/workflows/unit-tests-ubuntu-24.04.yml)

Runs after a successful Ubuntu build, and can also be started manually. It tests each of the three libraries in Release and Debug:

1. It downloads the `mle-core-mlert-ubuntu-24.04-<type>` artifact of the build that started it (of the newest build, when started manually).
2. It builds the tests in `mlert/test/linux/libMLERT-test` with CMake, for one library (`-DMLERT_FLAVOR=<flavor>`).
3. It runs them with `ctest`.

## Unit Tests (Windows 11)

<a href="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/unit-tests-windows-11.yml"><img src="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/unit-tests-windows-11.yml/badge.svg" alt="Unit Tests (Windows 11)"></a>

Workflow: [unit-tests-windows-11.yml](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/.github/workflows/unit-tests-windows-11.yml)

Runs after a successful Windows build, and can also be started manually. It tests the runtime and rehearsal libraries in Release and Debug, on `windows-11-arm` and `windows-2022`:

1. It downloads the `mle-core-mlert-windows-<type>` artifact of the build that started it (of the newest build, when started manually).
2. It builds the tests in `mlert/test/win32/libMLERT-test` with CMake, for one library (`-DMLERT_FLAVOR=<flavor>`). The rehearsal jobs require the test of the rehearsal DLL.
3. It runs them with `ctest`.

See [Windows Unit Tests](Windows-Unit-Tests).

## Sanitizers (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/sanitizers-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/sanitizers-ubuntu-24.04.yml/badge.svg" alt="Sanitizers (Ubuntu 24.04)"></a>

Workflow: [sanitizers-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/.github/workflows/sanitizers-ubuntu-24.04.yml)

Runs after a successful Ubuntu build, and can also be started manually. For each of the three libraries, it builds the library and the unit tests in Debug with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the tests and the fuzz replay. Any memory error, leak or undefined behavior fails the job.

The libraries that the Runtime Engine depends on are not instrumented.

## Fuzz (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/fuzz-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/fuzz-ubuntu-24.04.yml/badge.svg" alt="Fuzz (Ubuntu 24.04)"></a>

Workflow: [fuzz-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/.github/workflows/fuzz-ubuntu-24.04.yml)

Runs weekly (Sundays, 05:17 UTC) for 300 seconds, and can also be started manually, for 600 seconds unless another time is given. It fuzzes the workprint loaders of the rehearsal and inventor libraries with libFuzzer, AddressSanitizer and UndefinedBehaviorSanitizer. A crash fails the job, and the input that caused it is uploaded as the artifact `fuzz-crashes-<flavor>`.

The playprint loader is not fuzzed: a changed playprint soon gives a property a value of another kind, which the loader cannot check.

GitHub switches off scheduled workflows after 60 days without activity in the repository.

`<type>` is `Release` or `Debug`.

To build on your own system, see [CMake Build Instructions](CMake-Build-Instructions) or [Windows Build Instructions](Windows-Build-Instructions).
