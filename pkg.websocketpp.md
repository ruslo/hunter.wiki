* [Hunterized](https://github.com/hunter-packages/websocketpp)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/websocketpp/CMakeLists.txt)
* Added by [Antal Tátrai](https://github.com/tatraian) ([pr-400](https://github.com/ruslo/hunter/pull/400))

```cmake
hunter_add_package(websocketpp)
find_package(websocketpp CONFIG REQUIRED)
target_link_libraries(... websocketpp::websocketpp)
```