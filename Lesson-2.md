To begin lesson, open the terminal and change directory to the [smoothed-cmake-learning](https://github.com/dya4kov/smoothed-cmake-learning) project:
```bash
$ cd path/to/smoothed-cmake-learning
```
Switch to lesson 2 by typing:
```bash
$ git checkout lesson2
```

# Step 1: Moving Sources to a Subdirectory

In the project root location create the subdirectory **smoothed-math**:
```bash
$ mkdir smoothed-math
```
Next, move the files **main.cxx** and **main.h.in** to this directory as following:
```bash
$ mv main.cxx smoothed-math/smath.cxx
$ mv main.h.in smoothed-math/version.h.in
```
and in the **smath.cxx** change the include file from **main.h** to **smoothed-math/version.h**:
```c++
#include <smoothed-math/version.h>
```
The instructions for **CMake** to handle these files should be described in the new **CMakeLists.txt** placed to the directory **smoothed-math**. Create **CMakeLists.txt** with the following contents:
```cmake
# smoothed-math/CMakeLists.txt
# configure file version.h.in and place it to build directory
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/version.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/version.h
)
# build and install executable to prefix/bin
add_executable(smath smath.cxx)
install(TARGETS smath DESTINATION bin)
# copy configured header to prefix/include/smoothed-math
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/version.h DESTINATION include/smoothed-math)
```
Here all the operations which have to be done with the source files are moved from the project root **CMakeLists.txt**. However, for the last one we should indicate that sources are now in the **smoothed-math** directory. It is done with the command **add_subdirectory**:
```cmake
# project root CMakeLists.txt
project(smoothed-cmake-learning)
# setting version variables
set(VERSION_MAJOR 0)
set(VERSION_MINOR 1)
set(VERSION_PATCH 0)
# set include path as the build directory
include_directories(${PROJECT_BINARY_DIR})
# tell CMake to look for the further instructions in a subdirectory
add_subdirectory(smoothed-math)
```
The last command tells **CMake** to visit the subdirectory **smoothed-math** and perform operations listed here in the **CMakeLists.txt**.
Now go (create) the **build** directory, clean it (if necessary), build, and install the updated project:
```bash
$ cd build
$ rm -r ./*
$ cmake -DCMAKE_INSTALL_PREFIX=/path/to/smoothed-cmake-learning/install ../
$ make install
```

# Step 2: Adding a Library

