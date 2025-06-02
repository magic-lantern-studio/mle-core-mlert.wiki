Support for the Gtk+ toolkit has been added to the Magic Lantern Runtime library.

>[!Note]
> Currently only GTK+ v2.24.33 is supported on the Ubuntu 22.04 LTS 64-bit Linux platform. Work is in progress to support GTK+ v3.x.

# Dependencies

The GTK+ **libmlert** library implementation has the following dependencies:

* [Magic Lantern Utility Library](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-core-util-library-for-tools)
* [Magic Lantern Math Library](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform#build-the-core-math-libraries)

## Magic Lantern SDK

Build and installation instructions for the Magic Lantern SDK components can be found on the [SDK Build Environment for Linux Platform](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-for-Linux-Platform) wiki.

# Run CMake

The GTK+ libmlert library build environment uses **cmake**. It will check for the Gtk+ dependencies.

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/Core/mlert/linux
cmake -Hruntime -Bruntime_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug.

## Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -Hruntime -Bruntime_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _runtime_build_ directory. If successful you should see the following project in the _"Project Explorer"_:

![mlert-Release Eclipse IDE CMake Project](https://github.com/magic-lantern-studio/mle-core-mlert/blob/master/mlert/linux/gtk/doc/Eclipse-IDE_CMake_libmlert-Release_Project-Explorer_20250530.png)

# Build libmlert

Build the Magic Lantern Runtime library, **libmlert.so**:

~~~~~
cd runtime_build
make
~~~~~

# Install libmlert

To install the library, header files and documentation, do the following:

~~~~~
make install
~~~~~

The library will be installed in _$MLE_ROOT/lib/mle/runtime_. The header files will be installed in the _$MLE_ROOT/include/mle_ directory. HTML pages are populated in the _$MLE_ROOT/doc/core/html_ directory. The manual pages are installed into _$MLE_ROOT/doc/core/man_.

# Resources

* [How to configure a C/C++ project with Eclipse and CMake](https://jvgomez.github.io/pages/how-to-configure-a-cc-project-with-eclipse-and-cmake.html)