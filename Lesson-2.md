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
```cpp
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
install(
    FILES ${CMAKE_CURRENT_BINARY_DIR}/version.h 
    DESTINATION include/smoothed-math
)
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

At this step we are going to add a simple shared (dynamic) library to the project. Create the directory `smoothed-math/greetings` and put here the files **contents.h**:
```cpp
// smoothed-math/greetings/contents.h
#pragma once

namespace greetings {

void hello();

}
```
and **hello.cxx**:
```cpp
// smoothed-math/greetings/hello.cxx
#include <iostream>
#include <smoothed-math/greetings/contents.h>

void greetings::hello() {
    std::cout << "hello from the library greetings!" << std::endl;
}
```
The first file, **contents.h**, provides the namespace **greetings** and the **hello()** function interface. The function itself, which produce a simple message to standart output, is described in the second file **hello.cxx**. To build a library the proper **CMakeLists.txt** should also be added:
```cmake
# smoothed-math/greetings/CMakeLists.txt
# build and install library to prefix/lib
add_library(greetings SHARED hello.cxx)
install(TARGETS greetings DESTINATION lib)
# copy header to prefix/include
install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/contents.h 
        DESTINATION include/smoothed-math/greetings
)
```
Earlier, we used the **add_executable()** instruction to build a binary executable. Similarly, the **add_library()** provides a proper compiler options to build a library. By default, it results in a **static** library (with the .a extension), so the word **SHARED** is added to build a shared object (dynamic library).

Depending on the system, **CMake** automatically provides proper extensions: in linux shared objects usually have the extension .so, in macOS - .dylib. The given library name **greetings** is prefixed by **CMake** with **lib**, so the resulting filename for the library will be **libgreetings.so** (**libgreetings.dylib**). However, the given name **greetings** should be used as the reference to the library in other **CMake** instructions.

The next two lines are the instructions to copy the resulting library to `prefix/lib` and the library header to `prefix/include/smoothed-math/greetings`.

Finally, we should **add_subdirectory(greetings)** in the **CMakeLists.txt** from the parent directory **smoothed-math**:
```cmake
# configure file version.h.in and place it to build directory
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/version.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/version.h
)
# add the directory greetings to build the library
add_subdirectory(greetings)
# build and install executable smath to prefix/bin
add_executable(smath smath.cxx)
install(TARGETS smath DESTINATION bin)
# copy configured header to prefix/include
install(
    FILES ${CMAKE_CURRENT_BINARY_DIR}/version.h 
    DESTINATION include/smoothed-math
)
```
As soon as you finished with this, please go to the **build** directory and try run **cmake** and **make** to build this project. You will notice that compiler outputs the following error:
```
'smoothed-math/greetings/contents.h' file not found
``` 
during building the library from the file `smoothed-math/greetings/hello.cxx`. That is because our include path is set in the project root **CMakeLists.txt** as `include_directories(${PROJECT_BINARY_DIR})`. We did that because our configured header **version.h** is placed to the build directory (**PROJECT_BINARY_DIR**) and should be visible by other source files. So, the header **contents.h** which describes the contents of the library **greetings** should be referred from the project root directory (**PROJECT_SOURCE_DIR**). There are two possible ways to fix the error:
1. Add both the project root and the build directories to include path:
```cmake
include_directories(${PROJECT_BINARY_DIR})
include_directories(${PROJECT_SOURCE_DIR})
```
2. Place library header **contents.h** to build directory before building a library using **configure_file()**:
```cmake
# smoothed-math/greetings/CMakeLists.txt
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/contents.h
    ${CMAKE_CURRENT_BINARY_DIR}/contents.h
)
...
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/contents.h
        DESTINATION include/smoothed-math/greetings
```
Both ways provide the same result, however the second requires to specify configuration for each header in the project what may be difficult if the project is large. Choose the one which you prefer.
Try build the project again. Run:
```bash
$ make install
```
You will notice that the build runs correctly and places the files as follows:
```
Install the project...
-- Install configuration: ""
-- Installing: /your/prefix/bin/smath
-- Installing: /your/prefix/include/smoothed-math/version.h
-- Installing: /your/prefix/lib/libgreetings.so (or libgreetings.dylib)
-- Installing: /your/prefix/include/smoothed-math/greetings/contents.h
```

# Step 3: Linking a Library

At the previous step we have successfully built a library and placed it to the installation directory indicated in **CMAKE_INSTALL_PREFIX**. However, its contents are not called from the executable **smath**. First, let us add some code to **smath.cxx**:
```cpp
// smoothed-math/smath.cxx
#include <iostream>
#include <smoothed-math/version.h>
#include <smoothed-math/greetings/contents.h> // include the library interface

int main() {
    std::cout << "Smoothed CMake Learning, " 
              << "version "
              << VERSION_MAJOR << "."
              << VERSION_MINOR << "."
              << VERSION_PATCH << std::endl;
    greetings::hello(); // call the library function
}
```
Here we include the library interface described in `smoothed-math/greetings/hello.h` and execute the function **hello()** after the version information output.

Second, we must provide a link to the library for the executable **smath**, so that an operating system is able to load the library into memory at **smath** execution. Without that a linker will raise the error that the symbol **greetings::hello()** is not found.

**CMake** performs linking via the command **target_link_libraries()**. To link a library **greetings** to executable **smath** one should add the proper line to `smoothed-math/CMakeLists.txt`:
```cmake
...
# add the directory greetings to build the library
add_subdirectory(greetings)
# build executable smath
add_executable(smath smath.cxx)
# link executable smath with the library greetings
target_link_libraries(smath greetings)
...
```
Now you can build and install the project. One should note that as soon as library name **greetings** is added to our build system somewhere, it may be used accross other **CMakeLists.txt**. All the targets which depend on this particular library will be built and linked to it after the library is built.

The final setup is to provide the library location information to the operating system for the proper execution. To do that we need to add the path `/your/prefix/lib` to the environment variable **LD_LIBRARY_PATH** (**DYLD_LIBRARY_PATH** in macOS), so type in terminal:
```bash
$ export LD_LIBRARY_PATH=/your/prefix/lib:${LD_LIBRARY_PATH}
```
After that you can execute `/your/prefix/bin/smath` which should print:
```
Smoothed CMake Learning, version 0.1.0
hello from the library greetings!
```

# Step 4: Build a Library from Multiple Sources

This step is introduced to illustrate how easy it is to extend a library using **CMake**. Add the following file to the directory **greetings**:
```cpp
// smoothed-math/greetings/bye.cxx
#include <iostream>
#include <smoothed-math/greetings/contents.h>

void greetings::bye() {
	std::cout << "bye from library greetings!" << std::endl;
}
```
Next, add the function interface to the library header **contents.h**:
```cpp
// smoothed-math/greetings/contents.h
#pragma once

namespace greetings {

void hello();
void bye(); // new function

}
```
Modify **CMakeLists.txt** for the library by adding the new source file **bye.cxx**:
```cmake
# smoothed-math/greetings/CMakeLists.txt
...
add_library(greetings SHARED hello.cxx bye.cxx)
...
```
That is all, the library extension complete! Try call the new function from **smath.cxx**:
```cpp
// smoothed-math/smath.cxx
...
int main() {
...
    greetings::bye();
...
}
```

# Step 5: Linking Multiple Libraries

Let us add one more sample library. Create the directory `smoothed-math/fruits` and put here the files:
```cpp
// smoothed-math/fruits/contents.h
#pragma once

namespace fruits {

void apple();
void banana();

}
```
```cpp
// smoothed-math/fruits/apple.cxx
#include <iostream>
#include <smoothed-math/fruits/contents.h>

void fruits::apple() {
    std::cout << "I am an apple!" << std::endl;
}
```
```cpp
// smoothed-math/fruits/banana.cxx
#include <iostream>
#include <smoothed-math/fruits/contents.h>

void fruits::banana() {
    std::cout << "I am a banana!" << std::endl;
}
```

## Exercise: Add CMakeLists.txt to build the library "fruits"

After finishing with the exercise, do not forget to **add_subdirectory(fruits)** to `smoothed-math/CMakeLists.txt`. In **smath.cxx** add some fruit function calls:
```cpp
// smoothed-math/smath.cxx
#include <iostream>
#include <smoothed-math/version.h>
#include <smoothed-math/greetings/contents.h>
#include <smoothed-math/fruits/contents.h> // added library interface

int main() {
    std::cout << "Smoothed CMake Learning, " 
              << "version "
              << VERSION_MAJOR << "."
              << VERSION_MINOR << "."
              << VERSION_PATCH << std::endl;
    greetings::hello();
    fruits::apple();  // new library
    fruits::banana(); // function calls
    greetings::bye();
}
```
Finally, link libraries **fruits** and **greetings** with the **smath** executable:
```cmake
# smoothed-math/CMakeLists.txt
...
target_link_libraries(smath greetings fruits)
...
```