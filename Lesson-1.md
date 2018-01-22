# Step 1: The Ordinary Build

At this step we begin with a simple executable which prints out the current version number of the project.
Open the terminal and change directory to the [smoothed-cmake-learning](https://github.com/dya4kov/smoothed-cmake-learning) project:

```bash
$ cd path/to/smoothed-cmake-learning
```
Create the file **main.cxx** and put the following code into it:
```C++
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
```C++
// smoothed-cmake-learning/main.h
#pragma once
#define VERSION_MAJOR 0
#define VERSION_MINOR 0
#define VERSION_PATCH 0
```
```C++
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
```C++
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