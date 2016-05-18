* [Hunterized](https://github.com/msgpack/msgpack-c)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/msgpack/CMakeLists.txt)
* Added by [Antal Tátrai](https://github.com/tatraian) ([pr-406](https://github.com/ruslo/hunter/pull/406))
* Available since [v0.14.19](https://github.com/ruslo/hunter/releases/tag/v0.14.19)

```cmake
hunter_add_package(msgpack)
find_package(msgpack CONFIG REQUIRED)
target_link_libraries(... msgpack::msgpack)
```