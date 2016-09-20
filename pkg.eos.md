* [Official GitHub](https://github.com/patrikhuber/eos)
* [Hunterized](https://github.com/hunter-packages/eos)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/eos/foo.cpp)
* Available since [v0.15.28](https://github.com/ruslo/hunter/releases/tag/v0.15.28)

```cmake
hunter_add_package(eos)
find_package(eos CONFIG REQUIRED)
target_link_libraries(... eos::eos)
```