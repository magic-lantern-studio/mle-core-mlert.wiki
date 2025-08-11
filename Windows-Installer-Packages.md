An installer project is available for generating MSI packages for the Windows platform.

* **mlert_wix_package**: WIX project used to build Runtime Engine MSI packages for Release and Debug library artifacts

# WIX Project for MSI Packages

This is the preferred way to build the MSI packages for the Magic Lantern Runtime Engine libraries.

## Build mlert Release Package

Select the **Release** configuration in Visual Studio 2022 MleRT Solution. Build the package by right-clicking on the _mlert_wix_package_ Visual Studio 2022 project and selecting **Build**. The mlert Release library will be built and the artifacts will be placed into the MSI package.

The Release **mlert_wix_package.msi** file will be found in the _%MLE_HOME%\Core\mlert\win32\build\msvc17\mlert_wix_package\bin\x64\Release\en-US_ directory.

### Install mlert Release Package

TBD

## Build mlert Debug Package

Select the **Debug** configuration in Visual Studio 2022 MleRT Solution. Build the package by right-clicking on the _mlert_wix_package_ Visual Studio 2022 project and selecting **Build**. The mlert Debug library will be built and the artifacts will be placed into the MSI package.

The Debug **mlert_wix_package.msi** file will be found in the _%MLE_HOME%\Core\mlert\win32\build\msvc17\mlert_wix_package\bin\x64\Debug\en-US_ directory.

### Install mlert Debug Package

TBD