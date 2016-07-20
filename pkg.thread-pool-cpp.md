* [GitHub official](https://github.com/inkooboo/thread-pool-cpp)
* [Hunterized](https://github.com/hunter-packages/thread-pool-cpp)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/thread-pool-cpp/foo.cpp)

```cmake
hunter_add_package(thread-pool-cpp)
find_package(thread-pool-cpp CONFIG REQUIRED)
target_link_libraries(... thread-pool-cpp::thread-pool-cpp)
```