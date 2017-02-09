### cxxopts

* [Official](https://github.com/jarro2783/cxxopts)
* [Hunterized](https://github.com/hunter-packages/cxxopts)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/cxxopts/CMakeLists.txt)

```cmake
hunter_add_package(cxxopts)
find_package(cxxopts CONFIG REQUIRED)

target_link_libraries(... PUBLIC cxxopts::cxxopts)
```