* [Official](https://github.com/elucideye/aglet)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/aglet/CMakeLists.txt)

```cmake
hunter_add_package(aglet)
find_package(aglet CONFIG REQUIRED)
target_link_libraries(... aglet::aglet)
```