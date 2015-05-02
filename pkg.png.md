* [Official](http://libpng.sourceforge.net)
* [Hunterized](https://github.com/hunter-packages/libpng)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/PNG/CMakeLists.txt)

```cmake
hunter_add_package(PNG)
find_package(PNG CONFIG REQUIRED)

target_link_libraries(... PRIVATE PNG::png)
```
