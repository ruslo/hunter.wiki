* [Official](http://www.ijg.org/)
* [Hunterized](https://github.com/hunter-packages/jpeg)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/Jpeg/CMakeLists.txt)

```cmake
hunter_add_package(Jpeg)
find_package(JPEG CONFIG REQUIRED)
target_link_libraries(... JPEG::jpeg)
```