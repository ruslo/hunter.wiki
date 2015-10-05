* [Official](https://github.com/nlohmann/json/)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/nlohmann-json/CMakeLists.txt)
* Available since [v0.12.13](https://github.com/ruslo/hunter/releases/tag/v0.12.13)

```cmake
hunter_add_package(nlohmann-json)
find_package(nlohmann-json REQUIRED)
target_link_libraries(... nlohmann-json::nlohmann-json)
```