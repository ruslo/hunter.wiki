* [Official](http://tukaani.org/xz/)
* [Hunterized](https://github.com/hunter-packages/lzma)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/lzma/CMakeLists.txt)
* Available since [v0.18.17](https://github.com/ruslo/hunter/releases/tag/v0.18.17)

```cmake
hunter_add_package(lzma)
find_package(lzma CONFIG REQUIRED)
target_link_libraries(... lzma::lzma)
```