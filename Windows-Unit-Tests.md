The Windows unit tests of **libmlert**, the Magic Lantern Runtime Engine library, are built from the "_mlert/test/win32/libMLERT-test_" directory of [mle-core-mlert](https://github.com/magic-lantern-studio/mle-core-mlert). The test sources are those of the [Linux Unit Tests](Linux-Unit-Tests), in "_mlert/test/linux/libMLERT-test_". They use [Google Test](https://github.com/google/googletest) and are built with Visual Studio for x64.

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Differences from Linux](#differences-from-linux)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Build the Libraries](#build-the-libraries)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
  * [Replaying the Fuzz Seeds](#replaying-the-fuzz-seeds)
* [Continuous Integration](#continuous-integration)

# What Is Tested

Windows has two flavors of the library to test. There is no Inventor flavor.

| Flavor | Library tested | Built by project | Release | Debug |
|--------|----------------|------------------|--------:|------:|
| `runtime` | "_lib64\runtime\cdecl\mlert.lib_" (static) | `mlert_win32` | 308 | 316 |
| `rehearsal` | "_lib64\tools\mlert.lib_" (static) | `mlert_tools` | 356 | 364 |

The Debug libraries end in `d` (_mlertd.lib_). The runtime library loads a Digital Playprint and the rehearsal library loads a Digital Workprint. The areas that are tested, and what each checks, are those of the [Linux tests](Linux-Unit-Tests#what-is-tested).

## The Rehearsal DLL

The rehearsal player links _mlert.dll_, built by the project `mlert_rehearsal`. It has the same sources as `mlert_tools` but its own build settings, and the tests above are not run against it. One test of the DLL, `rehearsal-dll-plugin`, is part of the `rehearsal` flavor and is included in its counts: a plugin DLL registers an actor class through _mlert.dll_, and the program finds it. This shows that a program and its plugins share the class registries of the DLL.

To share them, the program and every plugin must be compiled with `MLE_RUNTIME_DLL` and linked with the import library of the DLL ("_lib64\rehearsal\mlert.lib_"). A module that links the static _mlert.lib_ gets its own copy of the registries.

# Differences from Linux

* **Tests that expect a crash or a hang.** Windows has no `fork`. Each such child is a new run of the test program, which replays the test up to the call that started it ("_compat/testSupportWin32.cxx_"). A child that fails is reported with the signal numbers that Linux would give.
* **Memory use** is measured with the debug C runtime in Debug, and by walking the heap in Release.
* **Keyboard.** The keys are Windows virtual key codes, and no window has the focus, so the keyboard is never active.
* **3D animation magic number.** The magic number field is a `long`, which is 4 bytes on Windows, so only the first 4 characters are checked.
* **Damaged playprints.** In Release, the loader does not check an index into a table of the title, so a damaged playprint can make it read outside the table. Whether that crashes depends on the compiler, so on Windows any value of a byte that has a known crash is allowed to crash.
* **DSO loading** loads DLLs. `DsoActor` uses the `MleActor` symbols that the test program exports. They are listed in "_CMakeLists.txt_", so a new use of the class in `DsoActor` may need a new entry.
* **Fuzzing.** The seeds are replayed, but the loaders are not fuzzed with libFuzzer.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| Visual Studio with the C++ desktop tools | 2022 or later, x64 | building the libraries and the tests |
| CMake | 3.22 or greater | configuring the build, and ctest |
| Git and a network connection | | CMake downloads Google Test (v1.17.0) |
| **mlert** of the flavor, in "_%MLE_ROOT%\lib64_" | Release or Debug | the library under test |
| **mlutil**, **mlmath** and **DWP**, in "_%MLE_ROOT%_" | the same configuration | needed by both flavors and the DLL |
| **DPP** and **playprint**, in "_%MLE_ROOT%_" | the same configuration | needed to build mlert, and by the runtime flavor |

The rehearsal DLL also needs the DLL configurations of mlutil (`ReleaseDSO` and `DebugDSO`) and of DWP (`DSO Release` and `DSO Debug`).

# Run the Tests Locally

## Build the Libraries

Install mle-core-util, mle-core-math, mle-core-dwp and mle-core-dpp into `MLE_ROOT`, in that order. Then build "_mlert\win32\build\msvc17\mlert.sln_" in the configuration that you want to test. The projects copy headers from "_%MLE_HOME%\Core\mlert_", so that must be the "_mlert_" directory of the repository (see [Windows Build Instructions](Windows-Build-Instructions)).

~~~~
> msbuild mlert\win32\build\msvc17\mlert.sln /p:Configuration=Release /p:Platform=x64
~~~~

To build only the static libraries, which are all that the tests other than `rehearsal-dll-plugin` need, add `/t:"mlert_win32;mlert_tools"`.

## Using CMake

From the directory of the repository, with `MLE_ROOT` set (PowerShell):
~~~~
> cmake -S mlert/test/win32/libMLERT-test -B build/libMLERT-test -A x64 -DMLERT_FLAVOR=rehearsal
> cmake --build build/libMLERT-test --config Release --parallel
> ctest --test-dir build/libMLERT-test -C Release --parallel 8 --output-on-failure
~~~~

| Option | Meaning |
|--------|---------|
| `MLERT_FLAVOR` | `runtime` (the default) or `rehearsal`. Use a build directory of its own for each flavor |
| `MLE_ROOT` | the installation to test. The default is the environment variable `MLE_ROOT` |
| `MLERT_REQUIRE_DLL_TEST` | if true, configuring fails when there is no rehearsal DLL. Otherwise its test is left out |

For Debug, use `Debug` in place of `Release` with `--config` and `-C`, with the Debug libraries installed.

The tests do not need the DLLs of an installed Magic Lantern. If "_C:\MagicLantern\bin64_" is on `PATH`, you can remove it for the test run.

A successful run ends with, for example (the rehearsal flavor, Debug):
~~~~
100% tests passed, 0 tests failed out of 364
~~~~

## Running a Subset of the Tests

Each case is a ctest test, so select them by name:
~~~~
> ctest --test-dir build/libMLERT-test -C Release -R SchedulerTest --output-on-failure
> ctest --test-dir build/libMLERT-test -C Release -R Dispatcher -N      # list without running
> ctest --test-dir build/libMLERT-test -C Release -R rehearsal-dll      # the DLL test
~~~~

Or run _exampleProgram_ with a Google Test filter:
~~~~
> build\libMLERT-test\Release\exampleProgram.exe --gtest_list_tests
> build\libMLERT-test\Release\exampleProgram.exe --gtest_filter=ClassRegistryTest.*
~~~~

## Replaying the Fuzz Seeds

`fuzz-replay` runs the seed files of the flavor through the loader, and, for the rehearsal flavor, `fuzz-mutate` runs random changes of them:
~~~~
> ctest --test-dir build/libMLERT-test -C Release -R "^fuzz"
~~~~

# Continuous Integration

[Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/unit-tests-windows-11.yml) runs after the [Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/continuous-integration-windows-msvc17.yml) workflow succeeds, for the same commit (it can also be started by hand). It runs both flavors in Release and Debug, on `windows-11-arm` and `windows-2022` (eight jobs). GitHub offers Windows 11 only on Arm, where the x64 tests run under emulation; Windows Server 2022 runs the same tests natively.

See also [Continuous Integration](Continuous-Integration).
