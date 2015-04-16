* [Official](http://www.remotesensing.org/libtiff/)
* [Hunterized](https://github.com/hunter-packages/tiff)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/TIFF/CMakeLists.txt)

```cmake
hunter_add_package(TIFF)
find_package(TIFF CONFIG REQUIRED)
target_link_libraries(... TIFF::libtiff)
```

Compatibility mode:
```cmake
hunter_add_package(TIFF)
find_package(TIFF REQUIRED)
include_directories(${TIFF_INCLUDE_DIR})
target_link_libraries(... ${TIFF_LIBRARIES})
```
