[Boost C++ libraries](boost.org) is a powerful tool which provides widely useful utilities and saves the development time. In this small tutorial we'll build Boost from sources and consider how to work with it in CMake.

# Download and Unpack Boost

At the [Boost download page](boost.org/users/download) please choose a source file **boost_1_x_y.tar.gz** where x, y should correspond the latest version (at the moment of writing x = 66, y = 0). Unpack it and change the directory to **boost_1_x_y**. The library has its own building tool called **Boost.Build** (**b2**). Library documentation is organized in \*.html files, and starting with the **index.html** one could obtain all the necessary informaiton.

# Install Boost.Build (b2)

**Boost.Build** is a build tool which provides a similar functional as **CMake** build system. Build instructions for the project subdirectories are written to \*.jam files (insted of **CMakeLists.txt**). By running **Boost.Build** binary **b2** in a directory containing **Jamroot** file the user initiates the build process. 

To install **b2** proceed to the directory `tools/build`. Run
```bash
$ ./boostrap.sh
```
with the default settings. That should produce **b2** binary in this directory. Next, you are able to install **b2** to a required location. For example, to install **b2** to `/usr/local`, execute the following:
```bash
$ ./b2 install --prefix=/usr/local
```
That should place **b2** to `/usr/local/bin` which is usually set for the **PATH** environment variable by default. Otherwise, you should add the specific `prefix/bin` to your **PATH**.

# Build Boost

