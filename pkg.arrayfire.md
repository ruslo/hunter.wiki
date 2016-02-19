* [Official](https://github.com/arrayfire/arrayfire)
* [Hunterized](https://github.com/hunter-packages/arrayfire)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/ArrayFire/CMakeLists.txt)
* Available since [v0.12.48](https://github.com/ruslo/hunter/releases/tag/v0.12.48)

```cmake
hunter_add_package(ArrayFire)
find_package(ArrayFire CONFIG REQUIRED)
target_link_libraries(... ArrayFire::af)
target_link_libraries(... ArrayFire::afcpu)
```