* [Official](https://github.com/liuliu/ccv)
* [Hunterized](https://github.com/headupinclouds/ccv)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/ccv/CMakeLists.txt)

```cmake
hunter_add_package(ccv)
find_package(ccv REQUIRED CONFIG)

target_link_libraries(... ccv::ccv)
```