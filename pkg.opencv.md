* [Official](https://github.com/Itseez/opencv)
* [Hunterized](https://github.com/hunter-packages/opencv/tree/hunter-2.4.11)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/OpenCV/CMakeLists.txt)
* Available since [v0.8.10](https://github.com/ruslo/hunter/releases/tag/v0.8.10)

Usage:
```cmake
hunter_add_package(OpenCV)
find_package(ZLIB CONFIG QUIET) # workaround for optional ZLIB requirement
find_package(TIFF CONFIG QUIET) # workaround for optional ZLIB requirement
find_package(OpenCV REQUIRED)

target_link_libraries(... PRIVATE ${OpenCV_LIBS})
```

### Bugs

* [optional requirements](https://github.com/ruslo/hunter/issues/81)

