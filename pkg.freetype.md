* [Official](http://www.freetype.org/download.html)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/freetype/CMakeLists.txt)
* Available since [v0.12.30](https://github.com/ruslo/hunter/releases/tag/v0.12.30)
* Added by [Denis A. Kerzhemanov](https://github.com/Dinno) ([pr-284](https://github.com/ruslo/hunter/pull/284))

```cmake
hunter_add_package(freetype)
find_package(freetype CONFIG REQUIRED)
target_link_libraries(... freetype::freetype)
```