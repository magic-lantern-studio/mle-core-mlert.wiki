The Magic Lantern Digital Runtime Library may be built using Visual Studio 2022.

These instructions build the Core runtime libraries for the Magic Lantern Studio SDK and tools.

## Table of Contents
  * [Dependencies](#dependencies)
  * [Visual Studio Build Instructions](#visual-studio-build-instructions)

# Dependencies

The following dependencies are required to build these libraries:

  * [Environment Variables](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-Visual-Studio#environment-variables)

# Visual Studio Build Instructions

These instructions build the Magic Lantern SDK Runtime Engine libraries for the Windows platform. 

  * Visual Studio 2022 Solution: _"%MLE_HOME%\Core\mlert\win32\build\msvc17\MleRT.sln"_
  * Visual Studio 2017 Solution: _"%MLE_HOME%\Core\mlert\win32\build\msvc15\MleRT.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"%MLE_HOME%\Core\mlert\win32\build\msvc10\MleRT.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"%MLE_HOME%\Core\mlert\win32\build\msvc8\MleRT.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _%$MLE_HOM%E\Core\mlert\win32\build\msvc6\MleRT.dsw"_ (**Obsolete**) 

The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlert.lib**_ | _"%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern Runtime Engine (Release) 
_**mlert.lib**_ | _"%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern Runtime Engine (Release) 
_**mlertd.lib**_ | _%MLE_ROOT%\lib64\runtime\stdcall"_ | Magic Lantern Runtime Engine (Debug)
_**mlertd.lib**_ | _%MLE_ROOT%\lib64\runtime\cdecl"_ | Magic Lantern Runtime Engine (Debug)
  
The library components that are built for the Rehearsal Player include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlert.dll**_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Magic Lantern Runtime Engine (Release DLL) 
_**mlert.lib**_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern Runtime Engine (Release DLL Symbols) 
_**mlertd.dll**_ | _"%MLE_ROOT%\bin64\rehearsal"_ | Magic Lantern Runtime Engine (Debug DLL)
_**mlertd.lib**_ | _"%MLE_ROOT\%lib64\rehearsal"_ | Magic Lantern Runtime Engine (Debug DLL Symbols)