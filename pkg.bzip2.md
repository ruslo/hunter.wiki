* [Official](http://bzip.org)
* [Hunterized](https://github.com/hunter-packages/bzip2)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/BZip2/CMakeLists.txt)
* Available since [v0.9.9](https://github.com/ruslo/hunter/releases/tag/v0.9.9)

```cmake
hunter_add_package(BZip2)

find_package(BZip2 CONFIG REQUIRED)
target_link_libraries(... BZip2::bz2)
```