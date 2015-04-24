* [Official](http://dlib.net/)
* [Official github fork](https://github.com/davisking/dlib)
* [Hunterized](https://github.com/hunter-packages/dlib)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/dlib/CMakeLists.txt)
* Available since [v0.9.2](https://github.com/ruslo/hunter/releases/tag/v0.9.2)

```cmake
hunter_add_package(dlib)
find_package(dlib CONFIG REQUIRED)
target_link_libraries(... dlib::dlib)
```