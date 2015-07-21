* [Hunterized](https://github.com/hunter-packages/hdf5)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/hdf5/CMakeLists.txt)

```cmake
hunter_add_package(hdf5)

find_package(ZLIB CONFIG REQUIRED)
find_package(szip CONFIG REQUIRED)
find_package(hdf5 CONFIG REQUIRED)

target_link_libraries(... hdf5)
```