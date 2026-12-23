The unit tests of **libmlert**, the Magic Lantern Runtime Engine library, are in the "_mlert/test/linux/libMLERT-test_" directory of [mle-core-mlert](https://github.com/magic-lantern-studio/mle-core-mlert). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform.

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
  * [Fuzzing the Loaders](#fuzzing-the-loaders)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The same common sources are built into three libraries, all named _libmlert_, which are installed in "_$MLE_ROOT/lib/runtime_", "_$MLE_ROOT/lib/rehearsal_" and "_$MLE_ROOT/lib/inventor_". The runtime library loads a Digital Playprint; the rehearsal and Inventor libraries load a Digital Workprint (the Inventor library is built from the rehearsal sources). The tests of the shared code are built for each of them, and each library has tests of its own. A **flavor** (`runtime`, `rehearsal` or `inventor`) is tested in one build, and a build is Release or Debug, so there are six test builds.

The tests are built into a shared library, _libmlerttest_, which the test runner, _exampleProgram_, loads together with Google Test and the Magic Lantern libraries. Each Google Test case is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases. The tests use a small stand-in title (its workprint, and the golden playprints, in "_title_") and small libraries that the tests of the DSO loader load (made in "_dso_").

| Flavor | Release | Debug |
|--------|--------:|------:|
| runtime | 308 | 316 |
| rehearsal | 355 | 363 |
| inventor | 345 | 353 |

The Debug library has code that Release does not (the printing of registries, the dump of the scheduler and the names of its items, and assertions), and the Debug builds test it: 10 tests run only in a Debug build and 2 only in a Release build. The following table gives the number of tests of each area in a Release build, for the runtime, rehearsal and Inventor flavors.

| Area | Tests (runtime / rehearsal / inventor) | Source | What it checks |
|------|-----------------------:|--------|----------------|
| Infrastructure | 3 / 3 / 3 | _testInfrastructure.cxx_ | the library links, the test fixture makes the title, and the scheduler has its six phases |
| Scheduler | 39 / 43 / 39 | _testMleScheduler.cxx_, _testMleSchedulerBehavior.cxx_ | `MleScheduler`: inserting phases and functions, running them in the order inserted (a phase inserted before another runs before it), removing a function (also from itself or an earlier one), a removed phase, the growth and reuse of the item memory, and the scheduler of a title |
| Events and dispatcher | 35 / 35 / 29 | _testMleEvent.cxx_, _testMleEventDispatcher.cxx_, _testEventDispatcherBehavior.cxx_ | `MleEvent` (the group and the id), and `MleEventDispatcher`: installing and uninstalling the callbacks of events (with the events of a table, and from every group), the return value of a dispatch, disabling and enabling an event or one callback, and event zero and negative events. The Inventor library has no `MleEvent` |
| Containers | 90 / 91 / 91 | _testMlePq.cxx_, _testMlePtrArray.cxx_, _testMlePtrContainer.cxx_, _testMlePtrDict.cxx_ | the priority queue (`MlePQ`), and the pointer array, container and dictionary: an empty container, adding, finding, changing and removing elements, a size of zero that grows, removing by a priority that is not there, and keeping the heap when an item is destroyed |
| Notification | 23 / 23 / 23 | _testNotifier.cxx_, _testMonitor.cxx_ | `MleNotifier` (a watcher is called with its key and client, in the order added, once for each request; removing one request or all of a key; an empty notifier is safe) and the monitor of an object (the watchers are told when it is deleted) |
| Object model | 35 / 74 / 74 | _testObjectModel.cxx_, _testMleActor.cxx_, and in the rehearsal and Inventor libraries _testMleActorClass.cxx_ and _testClassRegistries.cxx_ | the Actor, Role, Set, Group and Scene: an Actor has no Role at first and deletes its Role, the base classes do nothing when they are called, a Group takes Actors, a Scene deletes its Groups and their Actors, and the current Scene changes when another is made current. The rehearsal and Inventor libraries also test the registries of Actor and Set classes: a class is found by name, makes instances, copies the members of its superclass, and is deleted once |
| Media references | 8 / 13 / 13 | _testMleMediaRef.cxx_ | `MleMediaRef`: a new media reference has a converter and no references, the base converter treats the reference as the file name, setting and deleting the converter, and loading and unloading one or more references |
| DSO loading | 10 / 10 / 10 | _testMleDso.cxx_ | `mlLoadDSO`: a class without a name, or in a library that is not on the search path, is not loaded; a class in a library on the search path is loaded and initialized (each time it is loaded), the library can be named with the `lib` prefix, and a library without the init function for the class is an error |
| Set loader | 2 / 2 / 2 | _testLoader.cxx_ | without a loader no Set is loaded, and a Set is asked of the loader by its index and by its name |
| Keyboard | 11 / 11 / 11 | _testKeyboardPolled.cxx_ | the polled keyboard manager: it is the current manager until it is deleted, no key is down at first, a key is down from when it goes down until it goes up, keys down together, more keys than the table holds, a key that is not down going up, and the platform data that has no manager. In a Debug build, a second manager and `GetInputString` assert |
| 3D animation and characters | 26 / 26 / 26 | _test3dAnim.cxx_, _test3dChar.cxx_ | the registries of the 3D animations and characters: animations, sequences, characters, snippets and transitions are found by index and by name, a missing registry or name gives null, and reading a file gives null for no file name, a file that is not there, another magic number, or a file shorter than its header. In a Debug build, the registries and sequences are printed |
| Loading the title | 25 / 22 / 22 | _runtime/_: _testLoadPlayprint.cxx_, _testDamagedPlayprint.cxx_, _testActorGC.cxx_, _testLoadMediaRef.cxx_. Others: _testLoadWorkprint.cxx_ | **runtime:** the playprint of the title is opened and its table of contents read, a Role is bound to the Actors that have a binding and is on the Set under its Actor, a Scene loads by the index of its chunk, a media reference is loaded with its media, the actor registry (reading ints, the first slot of each chunk) works, and the golden playprint is loaded while every changed byte of it is either loaded or rejected. **rehearsal and Inventor:** the workprint of the title is loaded: a Group by name has its Actors in the order of the workprint, a Role is bound to its Actors and attached to its parent Role, a Scene has its Groups and is the current Scene, loading and deleting again and again gives back what was made, a Scene or an Actor of a class that is not there is reported and skipped, and an Actor class that is not registered (also the class of an Actor template) is loaded from its library, unless the library is not on the search path |
| Fuzz | 1 / 2 / 2 | _fuzz/_ | `fuzz-replay` runs the seeds of the flavor ("_fuzz/seeds/runtime_" playprints, or "_fuzz/seeds/workprint_") through the loader, and, for the rehearsal and Inventor libraries, `fuzz-mutate` runs 3000 mutations of them (with a fixed seed), both without a crash. A changed playprint soon gives a property a value of another kind, which the loader cannot check, so the runtime playprint is only replayed |

The tests find the title and the test libraries by the full path of the source and build directories, so they can run from any directory. They do not need a display.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.10 or greater | configuring the build, and ctest |
| Google Test | | the test framework (`libgtest-dev` on Ubuntu) |
| POSIX threads and `libdl` | | linked by the runner (part of the C library on Linux) |
| X11 development files | rehearsal only | the rehearsal library calls Xlib (`libx11-dev`; `libxt-dev` is also installed by CI) |
| **libmlert** of the flavor, in "_$MLE\_ROOT/lib/\<flavor\>_" | Release or Debug | the library under test |
| **libdwp**, **libmlmath** and **libmlutil** in "_$MLE\_ROOT/lib_" | the same build type | needed by all flavors |
| **libdpp** and **libplayprint** in "_$MLE\_ROOT/lib_" | the same build type | needed by the runtime flavor only |
| clang | optional | only to build the fuzzer with libFuzzer (`-DMLERTTEST_LIBFUZZER=ON`) |

On Ubuntu, install the tools and Google Test with:
~~~~
$ sudo apt-get install build-essential cmake pkg-config libgtest-dev libx11-dev libxt-dev
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where the libraries are installed. If it is not set, the build uses "_/opt/MagicLantern_". The build stops with an error if it cannot find a library (or its Debug version, with the postfix `d`) in the directory that it needs. Build and install the libraries first, in the build type that you want to test and in this order (see the [CMake Build Instructions](CMake-Build-Instructions#build-order)): mle-core-util and mle-core-math, then mle-core-dwp, then mle-core-dpp (for the runtime flavor), and then the player libraries of mle-core-mlert. For the Debug libraries, use `-DCMAKE_BUILD_TYPE=Debug` (see [Debug Builds](CMake-Build-Instructions#debug-builds)).

# Run the Tests Locally

The tests are built in a build directory of their own, for one flavor and one build type. The build type of the tests chooses the libraries that they are linked with: a Release build is linked with the Release libraries, and a Debug build with the libraries with the postfix `d` (each falls back on the other if its own is not installed). Use the same build type for all of the libraries and the tests: the Debug build of the tests defines `MLE_DEBUG`, which changes the layout of some classes of the libraries.

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env:
~~~~
$ make -f Makefile.tests libmlert-test          # build all flavors, in Release and Debug
$ make -f Makefile.tests libmlert-test_check    # build and run all of them
$ make -f Makefile.tests libmlert-test_clobber  # remove the build folders
~~~~

To run one flavor, use `libmlert-test_<flavor>`, `libmlert-test_<flavor>_check` and `libmlert-test_<flavor>_clobber`, and add `_release` or `_debug` for one build type, for example:
~~~~
$ make -f Makefile.tests libmlert-test_rehearsal_check_release
~~~~

The build folders, "_libMLERT-test\_\<flavor\>\_release_" and "_libMLERT-test\_\<flavor\>\_debug_", are made in "_$MLE\_HOME/Core/mlert/test/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
$ cmake -S mlert/test/linux/libMLERT-test -B build/libMLERT-test \
    -DMLERT_FLAVOR=rehearsal \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/libMLERT-test --parallel 4
$ ctest --test-dir build/libMLERT-test --output-on-failure -j4
~~~~

`MLERT_FLAVOR` is `runtime` (the default), `rehearsal` or `inventor`. Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). If Google Test is not installed in a standard place, add its directory to `CMAKE_PREFIX_PATH` (separate the directories with a semicolon).

A successful run takes a few seconds and ends with, for example (the rehearsal flavor, Debug):
~~~~
100% tests passed, 0 tests failed out of 363
~~~~

## Running a Subset of the Tests

Each case is a ctest test, so select them by name, for example the tests of the scheduler, or the fuzz tests:
~~~~
$ cd build/libMLERT-test
$ ctest -R SchedulerTest --output-on-failure
$ ctest -R "Dispatcher" -N      # list the tests without running them
$ ctest -R "^fuzz"              # the fuzz tests
~~~~

Or run _exampleProgram_ with a Google Test filter. It needs `MLE_ROOT`, and the libraries of the flavor in the library path:
~~~~
$ export MLE_ROOT=/opt/MagicLantern
$ export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib
$ ./exampleProgram --gtest_list_tests
$ ./exampleProgram --gtest_filter='ClassRegistryTest.*'
~~~~

## Fuzzing the Loaders

The fuzz target, _fuzzMlertLoad_, feeds files to the loader of the playprint (the runtime flavor) or of the workprint (the others). By default it is built with a driver that replays the files that it is given (the `fuzz-replay` and `fuzz-mutate` tests). To fuzz with libFuzzer, configure with clang and `-DMLERTTEST_LIBFUZZER=ON`, which builds _fuzzMlertLoad_ with libFuzzer, AddressSanitizer and UndefinedBehaviorSanitizer (the ctest fuzz tests are then not registered). Build the libraries with the same sanitizers (`-fsanitize=address,undefined`) so that the fuzzer sees the errors in them. See the [Fuzz workflow](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/.github/workflows/fuzz-ubuntu-24.04.yml) for the commands that CI runs.

# Continuous Integration

Three workflows run these tests:

* [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds, for the same commit (it can also be started by hand). It runs once for each flavor and build type (six jobs): it installs `build-essential`, `cmake`, `libgtest-dev`, `libx11-dev` and `libxt-dev`, downloads what the build installed in `MLE_ROOT` (the player libraries of mle-core-mlert with the libraries of mle-core-dpp, mle-core-dwp, mle-core-math and mle-core-util; the artifact `mle-core-mlert-ubuntu-24.04-Release` or `-Debug`), builds the tests and runs ctest with `--output-on-failure --verbose`, as in [Using CMake](#using-cmake).
* [Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/sanitizers-ubuntu-24.04.yml) builds the libraries and the tests of each flavor with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the whole suite and the fuzz replay under them. A memory error, a leak or undefined behavior fails the job.
* [Fuzz (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-mlert/actions/workflows/fuzz-ubuntu-24.04.yml) fuzzes the workprint loaders of the rehearsal and Inventor libraries with libFuzzer, each week or when started by hand. The playprint of the runtime library is not fuzzed. A crash fails the job and the input is uploaded.

See also [Continuous Integration](Continuous-Integration). On Windows, see [Windows Unit Tests](Windows-Unit-Tests).
