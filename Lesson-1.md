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
