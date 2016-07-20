* [Official GitHub](https://github.com/google/flatbuffers)
* [Hunterized](https://github.com/hunter-packages/flatbuffers)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/flatbuffers/foo.cpp)

```cmake
hunter_add_package(flatbuffers)
find_package(flatbuffers CONFIG REQUIRED)
target_link_libraries(... flatbuffers::flatbuffers)
```