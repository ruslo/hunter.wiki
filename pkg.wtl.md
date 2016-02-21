* [Official](https://github.com/alamaison/wtl)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/WTL/CMakeLists.txt)
* Available since [v0.12.49](https://github.com/ruslo/hunter/releases/tag/v0.12.49)
* Added by [Alexander Lamaison](https://github.com/alamaison) ([pr-329](https://github.com/ruslo/hunter/pull/329))

```cmake
hunter_add_package(WTL)
find_package(WTL CONFIG REQUIRED)
target_link_libraries(... WTL::WTL)
```