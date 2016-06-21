* [Official](http://www.winimage.com/zLibDll/minizip.html)
* [Hunterized](https://github.com/hunter-packages/minizip)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/minizip/foo.cpp)

```cmake
hunter_add_package(minizip)
find_package(minizip CONFIG REQUIRED)
target_link_libraries(... minizip::minizip)
```