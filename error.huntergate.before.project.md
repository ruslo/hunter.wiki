##### *What happens*

* CMake fatal error with message:
`[hunter ** FATAL ERROR **] Please set HunterGate *before* 'project' command`

##### Explanation

* Hunter designed to set some internal stuff like `CMAKE_CXX_COMPILER`. Such variables must be modified before `project` command to work correctly

##### *What to do*

* Set `HunterGate` before first project command:
```cmake
cmake_minimum_required(VERSION 3.0)
include("cmake/HunterGate.cmake")
HunterGate(
    URL ...
    SHA1 ...
)
project(Foo)
```