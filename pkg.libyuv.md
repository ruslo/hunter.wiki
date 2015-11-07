* [Official](https://freeswitch.org/stash/scm/sd/libyuv.git)
* [Hunterized](https://github.com/headupinclouds/libyuv/tree/hunter)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/libyuv/CMakeLists.txt)

```cmake
hunter_add_package(libyuv)
find_package(libyuv CONFIG REQUIRED)
target_link_libraries(... PUBLIC libyuv::yuv)
```