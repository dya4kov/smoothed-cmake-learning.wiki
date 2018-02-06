[Boost C++ libraries](boost.org) is a powerful tool which provides widely useful utilities and saves the development time. In this small tutorial we'll build Boost from sources and consider how to work with it in CMake.

# Download and Unpack Boost

At the [Boost download page](boost.org/users/download) please choose a source file **boost_1_x_y.tar.gz** where x, y should correspond the latest version (at the moment of writing x = 66, y = 0). Unpack it and change the directory to **boost_1_x_y**. The library has its own building tool called **Boost.Build** (**b2**). Library documentation is organized in \*.html files, and starting with the **index.html** one could obtain all the necessary informaiton.

# Build and Install Boost.Build (b2)

**Boost.Build** is a build tool which provides a similar functional as **CMake** build system. Build instructions for the project subdirectories are written to \*.jam files (insted of **CMakeLists.txt**). By running **Boost.Build** binary **b2** in a directory containing **Jamroot** file the user initiates the build process. 

To install **b2** proceed to the directory `tools/build` and run **bootstrap.sh**
```bash
$ cd tools/build
$ ./boostrap.sh
```
with the default settings. That should produce **b2** binary in this directory. Next, you are able to install **b2** to a required location. For example, to install **b2** to `/usr/local`, execute the following:
```bash
$ ./b2 install --prefix=/usr/local
```
That should place **b2** to `/usr/local/bin` which is usually set for the **PATH** environment variable by default. Otherwise, you should add the specific `prefix/bin` to your **PATH**.

# Build and Install Boost

At this step, change a directory to the root of Boost Libraries `/path/to/boost_1_x_y`. Most libraries are header only, so they do not require to build static and/or dynamic libraries. However, there is a list of libraries that should be built for usage:
```bash
$ b2 --show-libraries
    - atomic
    - chrono
    - container
    - context
    - coroutine
    - date_time
    - exception
    - fiber
    - filesystem
    - graph
    - graph_parallel
    - iostreams
    - locale
    - log
    - math
    - mpi
    - program_options
    - python
    - random
    - regex
    - serialization
    - signals
    - stacktrace
    - system
    - test
    - thread
    - timer
    - type_erasure
    - wave
```
By default, **b2** builds all of them what requires quite long time. The user may speedup the process by specifying only the necessary libraries. It is done with the command:
```bash
$ b2 --with-<library>
```
where `<library>` is the library name from the list above. User may also build almost all libraries and exclude the unnecessary ones with the command:
```bash
$ b2 --without-<library>
```
More options for the **Boost.Build** may be obtained via
```bash
$ b2 --help
```
In my case I specify the following:
* `--build-dir=/path/to/boost-build` - a directory to store build files;
* `--prefix=/path/to/boost-install` - a directory to install Boost headers and libraries after build;
* `toolset=gcc` or `toolset=darwin` - a platform setup (gcc - linux, darwin - macOS);
* `variant=release` - a production ready version without debug information;
* `cxxflags="-std=c++11"` - support for C++ 11 features;
* `install` - this option tells **b2** to install headers and libraries to **prefix**.

For the purposes of the Smoothed CMake Learning project let us build the **python** and **program_options** libraries:
```bash
$ b2 --build-dir=/path/to/boost-build --prefix=/path/to/boost-install toolset=gcc variant=release cxxflags="-std=c++11" install --with-python --with-program_options
```
If your **prefix** requires superuser priveleges do not forget to start the previous command with **sudo**.

# Using Boost libraries with CMake

**CMake** provides its standart tools for searching and using Boost libraries. In the **CMake** installation directory (`/path/to/cmake-prefix`) one may visit `share/cmake-x.y/Modules`. The file **FindBoost.cmake** provides the instructions to **CMake** to handle Boost libraries. For our case with the manual Boost installation the following options are useful:
```cmake
set(BOOST_ROOT /path/to/boost-install)
set(Boost_NO_BOOST_CMAKE           ON)
set(Boost_USE_RELEASE_LIBS         ON)
set(Boost_USE_MULTITHREADED        ON)
```
The variable **BOOST_ROOT** should keep the prefix path for our Boost installation. Some Boost distributions provide tools for libraries building with **CMake** what results in **.cmake** configuration file which contains package informaiton. **Boost_NO_BOOST_CMAKE** is **ON** to disable search for this file - we use the standart Boost installation with **Boost.Build** which does not provide **.cmake** configuration file. Other two variables are optional - the build above is already a release multithreaded version. They are useful if we have the complete setup of Boost with different variants.

After the initial Boost variables are set, one may use:
```cmake
find_package(Boost)
```
to find all available Boost libraries, or
```cmake
find_package(Boost COMPONENTS program_options iostreams)
```
to select only the required libraries. If one of the the requested libraries is missing, the variable **Boost_FOUND** will be set to **OFF** (false), but **CMake** will produce the build files. The option **REQUIRED** may be used to stop **CMake** execution if there is no requested library:
```cmake
find_package(Boost COMPONENTS REQUIRED program_options)
```
If the command succeeds it will produce the proper variables **Boost_INCLUDE_DIRS** and **Boost_LIBRARIES**. Finally, to set include directories for Boost and link with the Boost libraries one can use:
```cmake
if(Boost_FOUND)
  include_directories(${Boost_INCLUDE_DIRS})
  ...
  target_link_libraries(target ${Boost_LIBRARIES})
endif()
```
