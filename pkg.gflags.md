* [Official](https://github.com/gflags/gflags)
* [Hunterized](https://github.com/hunter-packages/gflags)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/gflags/foo.cpp)
* Available since [v0.16.3](https://github.com/ruslo/hunter/releases/tag/v0.16.3)

```cmake
hunter_add_package(gflags)
find_package(gflags CONFIG REQUIRED)
target_link_libraries(... gflags-static)
```