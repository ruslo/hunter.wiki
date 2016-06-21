* [Official](https://github.com/jhasse/poly2tri)
* [Hunterized](https://github.com/hunter-packages/poly2tri)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/poly2tri/foo.cpp)

```cmake
hunter_add_package(poly2tri)
find_package(poly2tri CONFIG REQUIRED)
target_link_libraries(... poly2tri::poly2tri)
```