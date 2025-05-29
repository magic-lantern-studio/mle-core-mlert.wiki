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
cmake -Hruntime -Bruntime_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

Note

To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug.