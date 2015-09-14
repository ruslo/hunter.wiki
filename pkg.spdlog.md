* [Official](https://github.com/gabime/spdlog)
* [Hunterized](https://github.com/hunter-packages/spdlog)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/spdlog/CMakeLists.txt)

```cmake
hunter_add_package(spdlog)

find_package(spdlog CONFIG REQUIRED)

target_link_libraries(... spdlog::spdlog)
```