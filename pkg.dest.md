* [Official GitHub](https://github.com/cheind/dest)
* [Hunterized](https://github.com/hunter-packages/dest)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/dest/foo.cpp)

```cmake
hunter_add_package(dest)
find_package(dest CONFIG REQUIRED)
target_link_libraries(... dest::dest)
```