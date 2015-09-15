* [Official](https://github.com/log4cplus/log4cplus)
* [Hunterized](https://github.com/hunter-packages/log4cplus)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/log4cplus/CMakeLists.txt)
* Available since [v0.12.9](https://github.com/ruslo/hunter/releases/tag/v0.12.9)

```cmake
hunter_add_package(log4cplus)
find_package(log4cplus CONFIG REQUIRED)
target_link_libraries(... log4cplus::log4cplus)
```
