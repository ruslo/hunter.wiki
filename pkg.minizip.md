* [Official](http://www.winimage.com/zLibDll/minizip.html)
* [Hunterized](https://github.com/hunter-packages/minizip)

```cmake
hunter_add_package(minizip)
find_package(minizip CONFIG REQUIRED)
target_link_libraries(... minizip::minizip)
```