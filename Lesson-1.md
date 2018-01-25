To begin lesson, open the terminal and change directory to the [smoothed-cmake-learning](https://github.com/dya4kov/smoothed-cmake-learning) project:
```bash
$ cd path/to/smoothed-cmake-learning
```
Switch to lesson 1 by typing:
```bash
$ git checkout lesson1
```

# Step 1: The Ordinary Build

At this step we begin with a simple executable which prints out the current version number of the project.

Create the file **main.cxx** and put the following code into it:
```cpp
#include <iostream>

#define VERSION_MAJOR 0
#define VERSION_MINOR 0
#define VERSION_PATCH 0

int main() {
    std::cout << "Smoothed CMake Learning, " 
              << "version "
              << VERSION_MAJOR << "."
              << VERSION_MINOR << "."
              << VERSION_PATCH << std::endl;
}
```
Next, build the executable **scl** using the **g++** compiler command:
```bash
$ g++ main.cxx -o scl
```
or using **gcc**, but explicitly identifying a link to the C++ standart library **-lstdc++**:
```bash
$ gcc main.cxx -o scl -lstdc++
```
Execute the binary via the command:
```
$ ./scl
```
# Step 2: Build with CMake
Now we perform the same procedure using **CMake**. The instructions for the build system are written in the **CMakeLists.txt** files. So, create the **CMakeLists.txt** in the root directory of the project. The first line of the file should specify the project name:
```cmake
project(smoothed-cmake-learning)
```
Next, add to **CMakeLists.txt** a line to build the executable **scl**:
```cmake
add_executable(scl main.cxx)
```
As **CMake** runs through the source files, it creates the proper build files which are convenient to place into a separate directory, which we call **build**, for example. Create the directory **build** in the project root and run **cmake** command from it:
```
$ mkdir build
$ cd build
$ cmake ../
```
At this point, **CMake** creates files which are necessary to build a project. Finally, to build the executable **scl**, run GNU **make** from the build directory:
```
$ make
```
The target **scl** should be built and placed to the **build** directory. You can run the program just here:
```
$ ./scl
```
# Step 3: Install with CMake
**CMake** can create the **install** rule for the generated GNU makefiles. To do this add to **CMakeLists.txt** the following line:
```cmake
install(TARGETS scl DESTINATION bin)
```
By default, the install prefix is set to `/usr/local`, so this line tells the build system to install the executable **scl** to the directory `/usr/local/bin` after it is built.
In the **build** directory, run the **cmake** command again:
```bash
$ cmake ../
```
The rule **install** should be now available in the generated GNU makefile. The installation to `/usr/local` is usually performed with superuser permission (**sudo**) which requires you to type a password:
```bash
$ sudo make install
```
As soon as `/usr/local/bin` is in your **PATH** environment variable (check it by typing in terminal `echo $PATH`), you are able to run scl as follows:
```bash
$ scl
```
To specify another install prefix, run **CMake** from the **build** directory with a required prefix passed to a **CMake** variable **CMAKE_INSTALL_PREFIX** (for example, `/path/to/smoothed-cmake-learning/install`). In order to avoid errors at changing default install prefix, clean the **build** directory:
```bash
$ rm -r ./*
```
Then run **cmake**:
```bash
$ cmake -DCMAKE_INSTALL_PREFIX=/path/to/smoothed-cmake-learning/install ../
```
Notice that passing values to **CMake** variables from command line starts with _-D_: `-D{VARIABLE_NAME}`.
If `/path/to/smoothed-cmake-learning/install` is somewhere in your **home** directory (`$ echo $HOME`), superuser permission is not necessary:
```bash
$ make install
```
To run the program scl, just type:
```bash
$ /path/to/smoothed-cmake-learning/install/bin/scl
```
or add `/path/to/smoothed-cmake-learning/install/bin` to your **PATH**
```bash
$ export PATH=/path/to/smoothed-cmake-learning/install/bin:${PATH}
```
and then run:
```bash
$ scl
```
# Step 4: Set Up Include Directories with CMake
To study the **CMake** way to handle header files let us place macro definitions of version variables from **main.cxx** to **main.h**, and include it:
```cpp
// smoothed-cmake-learning/main.h
#pragma once
#define VERSION_MAJOR 0
#define VERSION_MINOR 0
#define VERSION_PATCH 0
```
```cpp
// smoothed-cmake-learning/main.cxx
#include <iostream>
#include "main.h"
int main() {
    std::cout << "Smoothed CMake Learning, " 
              << "version "
              << VERSION_MAJOR << "."
              << VERSION_MINOR << "."
              << VERSION_PATCH << std::endl;
}
```
As soon as files **main.cxx** and **main.h** are in the same directory, **main.h** is visible at compilation, so you can go to the **build** directory and build your project without issues. However, the proper way is to specify include directories for compiler so that you are able to use the following notation:
```cpp
#include <main.h>
```
It can be done with the following command in **CMakeLists.txt**:
```cmake
include_directories(${PROJECT_SOURCE_DIR})
```
The variable **PROJECT_SOURCE_DIR** contains the path to the project root directory which we pass as parameter at **cmake** command execution. The command above passes the include path to compiler as `-I${PROJECT_SOURCE_DIR}` via the build system, so that **main.h** becomes visible.
The variable **CMAKE_CURRENT_SOURCE_DIR** contains the path to the directory, which contains the **CMakeLists.txt** from which it is referred. So, for the **CMakeLists.txt** in the project root  **CMAKE_CURRENT_SOURCE_DIR** and **PROJECT_SOURCE_DIR** are the same, and one may write here:
```cmake
include_directories(${CMAKE_CURRENT_SOURCE_DIR})
```
# Step 5: Install Header Files
Software is usually distributed with the pre-built binary executables (`prefix/bin`) and libraries (`prefix/lib`). The option for developers also include installation of header files which provide interfaces for libraries, so that you are able to use functional of other projects in your code. Installation of headers is performed via the command:
```cmake
install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/main.h DESTINATION include)
```
where **include** - the usual name for a directory to store header files. **CMake** creates the **include** directory at specified prefix path and copies the file into it.
The current **CMakeLists.txt** should look like:
```cmake
project(smoothed-cmake-learning)

include_directories(${PROJECT_SOURCE_DIR})

add_executable(scl main.cxx)
install(TARGETS scl DESTINATION bin)
install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/main.h DESTINATION include)
```
# Step 6: Configure Headers with CMake
**CMake** allows to configure files before building. For example, values of **CMake** variables may be passed into project header files what is convenient way to set up the `#define` statements. By the agreement, header files that should be configured are named via ".in". Now, create the file **main.h.in** in the project root directory:
```cpp
#pragma once
#define VERSION_MAJOR @VERSION_MAJOR@
#define VERSION_MINOR @VERSION_MINOR@
#define VERSION_PATCH @VERSION_PATCH@
```
The difference between **main.h.in** and the **main.h** is that macro definitions are set with the values placed between '@' symbols as `@VARIABLE_NAME@`. Values for these variables are placed by CMake during configuration of the **main.h.in**.
First, add variables and their values to the **CMakeLists.txt** under the project name:
```cmake
set(VERSION_MAJOR 0)
set(VERSION_MINOR 0)
set(VERSION_PATCH 0)
```
Next, proceed to configuring the file **main.h.in**. **CMake** provides the following command (whitespaces are omitted):
```cmake
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/main.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/main.h
)
```
Here **CMAKE_CURRENT_BINARY_DIR** contains the path to the root of our **build** directory (the same as **PROJECT_BINARY_DIR**). If the file is not in the project root directory (**PROJECT_SOURCE_DIR**), **CMake** creates the corresponding subfolder in the build directory, and path to it is contained in **CMAKE_CURRENT_BINARY_DIR**. It is convenient to place the configured files to the build directory so that contents of a project root are not changed. But, the correct include path and the path for **main.h** to install should be now specified as follows:
```cmake
include_directories(${PROJECT_BINARY_DIR})
```
```cmake
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/main.h DESTINATION include)
```
The resulting **CMakeLists.txt** ('#' is used for comments):
```cmake
project(smoothed-cmake-learning)
# setting version variables
set(VERSION_MAJOR 0)
set(VERSION_MINOR 0)
set(VERSION_PATCH 0)
# configure file main.h.in and place it to build directory
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/main.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/main.h
)
# set include path as the build directory
include_directories(${PROJECT_BINARY_DIR})
# build and install executable to prefix/bin
add_executable(scl main.cxx)
install(TARGETS scl DESTINATION bin)
# copy configured header to prefix/include
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/main.h DESTINATION include)
```
Now it is possible to play with the versioning: change it in **CMakeLists.txt**, build, and run the executable scl.