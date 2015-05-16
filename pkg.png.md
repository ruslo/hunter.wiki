* [Official](http://libpng.sourceforge.net)
* [Hunterized](https://github.com/hunter-packages/libpng)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/PNG/CMakeLists.txt)

```cmake
hunter_add_package(PNG)
find_package(PNG CONFIG REQUIRED)

target_link_libraries(... PRIVATE PNG::png)
```

Compatibility mode:
```cmake
hunter_add_package(PNG)
find_package(PNG REQUIRED)

include_directories(${PNG_INCLUDE_DIRS})
target_link_libraries(... ${PNG_LIBRARIES})
add_definitons(${PNG_DEFINITIONS})
```