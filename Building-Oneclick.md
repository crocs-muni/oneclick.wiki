Building Oneclick using CMake is pretty straightforward. You will need at least CMake-3.4.0 and compiler with c++11 support implemented (e.g. at least gcc-4.9 or MSVC2013).

## Building example (Unix Makefile generator)
_Prerequisities:_
* gcc-4.9
* cmake-3.4.0  
  
_Build steps:_  
* Set source and building directory in cmake-gui. In _CMAKE_BUILD_TYPE_ you can specify Debug, Release, RelWithDebInfo or MinSizeRel. If you intend to run Oneclick on other machine without building again, check _STATIC_BUILD_ option.  
* Click Configure and then Generate.  
* Navigate to previously set build directory and use `make` to build binary

You can then try running Oneclick using following commands:

    cd run
    ./oneclick

If you did everything right, Oneclick should start and immediately end with error and write its usage. For more instructions on how to correctly run the binary, refer to this [page](Running-Oneclick). CMake can be used to generate project files for variety of IDEs.

_Note: If you have installed QtCreator you can create Qt project directly from CMakeLists.txt instead of running CMake. Set running directory of this project to directory oneclick/run._

