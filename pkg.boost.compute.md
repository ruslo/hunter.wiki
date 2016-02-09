### Boost.compute

* [Official](https://github.com/boostorg/compute)
* [Hunterized](https://github.com/hunter-packages/boost-compute)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/Boost-compute/CMakeLists.txt)
* Available since [v0.12.45](https://github.com/ruslo/hunter/releases/tag/v0.12.45)

```cmake
hunter_add_package(BoostCompute)
find_package(BoostCompute CONFIG REQUIRED)
target_link_libraries(... BoostCompute::boost_compute)
```