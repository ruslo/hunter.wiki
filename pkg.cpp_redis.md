* [Official](https://github.com/Cylix/cpp_redis)
* [Official github fork](https://github.com/Cylix/cpp_redis)
* [Hunterized](https://github.com/hunter-packages/cpp_redis)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/cpp_redis/CMakeLists.txt)
* Available since [v0.18.51](https://github.com/ruslo/hunter/releases/tag/v0.18.51)

```cmake
hunter_add_package(cpp_redis)
find_package(cpp_redis CONFIG REQUIRED)
target_link_libraries(... cpp_redis::cpp_redis)
```