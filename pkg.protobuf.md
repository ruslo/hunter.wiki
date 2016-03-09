* [Official](https://github.com/google/protobuf)
* [Hunterized](https://github.com/hunter-packages/protobuf)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/Protobuf/CMakeLists.txt)
* Available since [v0.12.54](https://github.com/ruslo/hunter/releases/tag/v0.12.54)
* Added by [Antal Tátrai](https://github.com/tatraian) ([pr-340](https://github.com/ruslo/hunter/pull/340))

```cmake
hunter_add_package(Protobuf)
find_package(Protobuf CONFIG REQUIRED)
target_link_libraries(... Protobuf::libprotobuf)
```