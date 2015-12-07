* [Official](http://half.sourceforge.net)
* [Hunterized](https://github.com/headupinclouds/half/tree/hunter)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/half/CMakeLists.txt)
* Added by [David Hirvonen](https://github.com/headupinclouds) ([pr-286](https://github.com/ruslo/hunter/pull/286))

```cmake
hunter_add_package(half)
find_package(half CONFIG REQUIRED)
target_link_libraries(... half::half)
```