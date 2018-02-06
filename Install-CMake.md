**CMake** installation files for all popular platforms  may be found at its official website [https://cmake.org/download](https://cmake.org/download). There are two ways to install **CMake**: using pre-built binary distributions for specific systems or building it from source files for your platform.

# Install Binary Distributions

## macOS

Download file [cmake-x.y.z-Darwin-x86_64.dmg](https://cmake.org/download) where x.y.z - the current version. Click to open it, the usual macOS installation window should appear.

![CMake Install macOS](./images/CMake_install_macOS.png)

Move **CMake** to Applications. For the **CMake** tutorial we will need the command line interface for the **CMake** commands: **cmake**, **ctest**, and **cpack**. To install these commands to `/usr/local/bin` just type:
```bash
$ sudo "/Applications/CMake.app/Contents/bin/cmake-gui" --install
```
or add the desired location:
```bash
$ sudo "/Applications/CMake.app/Contents/bin/cmake-gui" --install=/your/cmake/path/bin
```
Do not forget to add `/your/cmake/path` to the **PATH** variable:
```bash
$ export PATH=/your/cmake/path/bin:${PATH}
```

## Linux

Download file [cmake-x.y.z-Darwin-x86_64.dmg](https://cmake.org/download) where x.y.z - the current version. Click to open it, the usual macOS installation window should appear.