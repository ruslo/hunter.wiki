* [GitHub Official](https://github.com/cxong/tinydir)
* [Hunterized](https://github.com/hunter-packages/tinydir)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/tinydir/foo.cpp)

```cmake
hunter_add_package(tinydir)
find_package(tinydir CONFIG REQUIRED)
target_link_libraries(... tinydir::tinydir)
```