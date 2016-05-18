* [Hunterized](https://github.com/msgpack/msgpack-c)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/msgpack/CMakeLists.txt)
* Added by [Antal Tátrai](https://github.com/tatraian) ([pr-406](https://github.com/ruslo/hunter/pull/406))

```cmake
hunter_add_package(msgpack)
find_package(msgpack CONFIG REQUIRED)
target_link_libraries(... msgpack::msgpack)
```