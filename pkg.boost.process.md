* [Official](https://github.com/BorisSchaeling/boost-process)
* [Hunterized](https://github.com/alamaison/boost-process/tree/cmake)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/Boost-process/CMakeLists.txt)
* Added by [Alexander Lamaison](https://github.com/alamaison) ([pr-330](https://github.com/ruslo/hunter/pull/330))
* Available since [v0.12.50](https://github.com/ruslo/hunter/releases/tag/v0.12.50)

```cmake
hunter_add_package(BoostProcess)
find_package(BoostProcess CONFIG REQUIRED)
target_link_libraries(... BoostProcess::boost_process)
```