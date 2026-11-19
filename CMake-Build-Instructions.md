This page describes how to build the Magic Lantern Runtime Engine (mlert) libraries.

## Table of Contents
* [Dependencies](#dependencies)
* [Build Order](#build-order)
* [Rehearsal Player Library CMake Instructions](#rehearsal-player-library-cmake-instructions)
  * [Run CMake](#run-cmake)
    * [Eclipse IDE Support](#eclipse-ide-support)
  * [Build libmlert (rehearsal)](#build-libmlert-rehearsal)
  * [Install libmlert (rehearsal)](#install-libmlert-rehearsal)
* [Runtime Player Library CMake Instructions](#runtime-player-library-cmake-instructions)
  * [Run CMake](#run-cmake-1)
  * [Build libmlert (runtime)](#build-libmlert-runtime)
  * [Install libmlert (runtime)](#install-libmlert-runtime)
* [Inventor Player Library CMake Instructions](#inventor-player-library-cmake-instructions)
  * [Run CMake](#run-cmake-2)
  * [Build libmlert (inventor)](#build-libmlert-inventor)
  * [Install libmlert (inventor)](#install-libmlert-inventor)
* [GTK Runtime Library CMake Instructions](#gtk-runtime-library-cmake-instructions)
* [Debug Builds](#debug-builds)
* [Troubleshooting](#troubleshooting)
* [Resources](#resources)

# Dependencies

* CMake version 3.10 or greater
* A C/C++ compiler with C++17 support (for example, GCC 7 or later)
* pkg-config
* The X11 and Xt development files (Ubuntu: `libx11-dev` and `libxt-dev`)
* The Magic Lantern libraries and header files, installed in _$MLE_ROOT_ (the default is _/opt/MagicLantern_):

| Library | Needs |
|---------|-------|
| Rehearsal player (_libmlert_ in _lib/rehearsal_) | **mle-core-util**, **mle-core-math**, **mle-core-dwp** |
| Runtime player (_libmlert_ in _lib/runtime_) | **mle-core-util**, **mle-core-math**, **mle-core-dpp** (the _libplayprint_ header files) |
| Inventor player (_libmlert_ in _lib/inventor_) | **mle-core-util**, **mle-core-math**, **mle-core-dwp** |

>[!Note]
> The mlert CMake builds look for their dependencies under _$MLE_ROOT_. If the **MLE_ROOT** environment variable is not set, _/opt/MagicLantern_ is used.

On Ubuntu, the build tools and X11 development files can be installed with:

~~~~~
sudo apt-get install build-essential cmake pkg-config libx11-dev libxt-dev
~~~~~

# Build Order

Build and install the Magic Lantern libraries into _$MLE_ROOT_ in this order:

1. **mle-core-util** and **mle-core-math**
2. **mle-core-dwp**
3. **mle-core-dpp** (needed by the runtime player library)
4. The **mle-core-mlert** player libraries

Each library must be installed (`make install`) before a library that depends on it is built.

The three player libraries are separate CMake projects. They are all named _libmlert_, so each one installs into its own directory under _$MLE_ROOT/lib_ (_rehearsal_, _runtime_ and _inventor_).

# Rehearsal Player Library CMake Instructions

The _**libmlert**_ Magic Lantern Rehearsal Player Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libmlert_. The autoconf process will soon be deprecated (TBD).

## Run CMake

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/Core/mlert/linux/rehearsal
cmake -H. -Brehearsal_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. You may also wish to use a -B <path-to-build> that is more informative (i.e. -Brehearsal_debug). See [Debug Builds](#debug-builds).

### Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -H. -Brehearsal_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _rehearsal_release_ directory.

## Build libmlert (rehearsal)

Build the Magic Lantern Rehearsal Player library, **libmlert.so**:

~~~~~
cd rehearsal_release
make
~~~~~

## Install libmlert (rehearsal)

To install the libraries and header files, do the following:

~~~~~
make install
~~~~~

The libraries (**libmlert.so** and **libmlert.a**) will be installed in _$MLE_ROOT/lib/rehearsal_. The header files will be installed in the _$MLE_ROOT/include/mle_ directory.

# Runtime Player Library CMake Instructions

The _**libmlert**_ Magic Lantern Runtime Player Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libmlert_. The autoconf process will soon be deprecated (TBD).

## Run CMake

~~~~~
cd $MLE_HOME/Core/mlert/linux/runtime
cmake -H. -Bruntime_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. See [Debug Builds](#debug-builds).

>[!Note]
> The runtime player library includes Digital Playprint header files (for example, _mle/ppinput.h_ and _mle/chunk.h_). Build and install **mle-core-dpp** (_libplayprint_) first.

## Build libmlert (runtime)

~~~~~
cd runtime_release
make
~~~~~

## Install libmlert (runtime)

~~~~~
make install
~~~~~

The libraries will be installed in _$MLE_ROOT/lib/runtime_ and the header files in _$MLE_ROOT/include/mle_.

# Inventor Player Library CMake Instructions

The _**libmlert**_ Magic Lantern Inventor Player Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libmlert_. The autoconf process will soon be deprecated (TBD).

## Run CMake

~~~~~
cd $MLE_HOME/Core/mlert/linux/inventor
cmake -H. -Binventor_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. See [Debug Builds](#debug-builds).

## Build libmlert (inventor)

~~~~~
cd inventor_release
make
~~~~~

## Install libmlert (inventor)

~~~~~
make install
~~~~~

The libraries will be installed in _$MLE_ROOT/lib/inventor_ and the header files in _$MLE_ROOT/include/mle_.

>[!Note]
> The rehearsal, runtime and inventor libraries install the same set of header files into _$MLE_ROOT/include/mle_. Installing more than one overwrites the headers with those from the library installed last.

# GTK Runtime Library CMake Instructions

A CMake build for the GTK runtime library is located in _$MLE_HOME/Core/mlert/linux/gtk/runtime_. It additionally requires the GTK 2 development files and **gtkgl-2.0** (found with pkg-config), which are not available in the standard Ubuntu 24.04 package repositories.

~~~~~
cd $MLE_HOME/Core/mlert/linux/gtk/runtime
cmake -H. -Bgtk_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
cd gtk_release
make
make install
~~~~~

The libraries will be installed in _$MLE_ROOT/lib/mle/runtime_.

>[!Note]
> The GTK runtime library is not part of the continuous integration builds.

# Debug Builds

A Debug build produces libraries with a **d** suffix (for example, _libmlertd.so_ and _libmlertd.a_), installed in the same _lib/rehearsal_, _lib/runtime_ or _lib/inventor_ directory as the Release libraries. The Debug build needs the Debug versions of the libraries it depends on (for example, _libmlutild_, _libmlmathd_ and _libdwpd_) to be installed.

~~~~~
cd $MLE_HOME/Core/mlert/linux/rehearsal
cmake -H. -Brehearsal_debug -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
cd rehearsal_debug
make
make install
~~~~~

# Troubleshooting

| Message | Cause and fix |
|---------|---------------|
| `Compatibility with CMake < 3.5 has been removed from CMake` | The `CMakeLists.txt` asks for an old CMake version. The mlert CMake files require version 3.10 or greater; update the `cmake_minimum_required` line. |
| `Could NOT find DWP` (or `MLUTIL`, `MLMATH`) | The library or its header files are not installed in _$MLE_ROOT_. Build and install it first, and check that the **MLE_ROOT** environment variable is correct. |
| `fatal error: X11/Xlib.h: No such file or directory` or `X11/Intrinsic.h` | Install the X11 and Xt development files (Ubuntu: `sudo apt-get install libx11-dev libxt-dev`). |
| `fatal error: mle/ppinput.h: No such file or directory` or `mle/chunk.h` (runtime player library) | The Digital Playprint header files are not installed. Build and install **mle-core-dpp** (_libplayprint_) first. |
| `Could NOT find GTK2` or `gtkgl-2.0` (GTK runtime) | Install the GTK 2 and gtkgl-2.0 development packages. They are not available in the standard Ubuntu 24.04 repositories. |

# Resources

* [How to configure a C/C++ project with Eclipse and CMake](https://jvgomez.github.io/pages/how-to-configure-a-cc-project-with-eclipse-and-cmake.html)
