## Step 1: The Ordinary Build

At this step we begin with a simple executable which prints out the current version number of the project.
Open the terminal and change directory to the smoothed-cmake-learning project:

```bash
$ cd path/to/smoothed-cmake-learning
```
Create the file main.cxx and put the following code into it:
```C++
#include <iostream>

#define SP_VERSION_MAJOR 0
#define SP_VERSION_MINOR 0
#define SP_VERSION_PATCH 0

int main() {
	std::cout << "Smoothed Particles, " 
	          << "version "
	          << SP_VERSION_MAJOR << "."
	          << SP_VERSION_MINOR << "."
	          << SP_VERSION_PATCH << std::endl;
}
```
