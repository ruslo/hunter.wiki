* [Hunterized](https://github.com/hunter-packages/convertutf)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/convertutf/foo.cpp)

```cmake
hunter_add_package(convertutf)
find_package(convertutf CONFIG REQUIRED)
target_link_libraries(... convertutf::convertutf)
```