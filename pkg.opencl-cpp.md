Platforms: Windows VS12+/MSYS, Linux (limited by OpenCL package)

Adds c++ wrappers for Opencl, http://github.khronos.org/OpenCL-CLHPP/

* [Official](https://github.com/KhronosGroup/OpenCL-CLHPP)
* [Hunterized](https://github.com/hunter-packages/OpenCL-CLHPP)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/OpenCL-cpp/CMakeLists.txt)
* Available since [v0.17.13](https://github.com/ruslo/hunter/releases/tag/v0.17.13)

##### Usage:
```cmake
hunter_add_package(OpenCL-cpp)
find_package(OpenCL-cpp CONFIG REQUIRED)

target_link_libraries(... PRIVATE OpenCL-cpp::OpenCL-cpp)
```