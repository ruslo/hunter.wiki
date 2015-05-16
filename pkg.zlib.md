* [Official](https://github.com/madler/zlib)
* [Hunterized](https://github.com/hunter-packages/zlib/tree/hunter)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/ZLIB/CMakeLists.txt)

```cmake
hunter_add_package(ZLIB)
find_package(ZLIB CONFIG REQUIRED)
target_link_libraries(... ZLIB::zlib)
```

Compatibility mode:
```cmake
hunter_add_package(ZLIB)
find_package(ZLIB REQUIRED)
include_directories(${ZLIB_INCLUDE_DIRS})
target_link_libraries(... ${ZLIB_LIBRARIES})
```