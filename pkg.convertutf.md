* [Hunterized](https://github.com/hunter-packages/convertutf)

```cmake
hunter_add_package(convertutf)
find_package(convertutf CONFIG REQUIRED)
target_link_libraries(... convertutf::convertutf)
```