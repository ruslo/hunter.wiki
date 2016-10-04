* [Official](https://github.com/xianyi/OpenBLAS)
* [Hunterized](https://github.com/hunter-packages/OpenBLAS)
* Available since [v0.16.4](https://github.com/ruslo/hunter/releases/tag/v0.16.4)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/OpenBLAS/foo.cpp)

```cmake
hunter_add_package(OpenBLAS)
find_package(OpenBLAS CONFIG REQUIRED)
target_link_libraries(... OpenBLAS::OpenBLAS)
```