* [Official](http://libpng.sourceforge.net)
* [Hunterized](https://github.com/alamaison/libpng)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/PNG/CMakeLists.txt)

```cmake
hunter_add_package(PNG)
find_package(PNG REQUIRED)

target_compile_definitions(... PRIVATE ${PNG_DEFINITIONS})
target_include_directories(... PRIVATE ${PNG_INCLUDE_DIRS})
target_link_libraries(... PRIVATE ${PNG_LIBRARIES})
```
