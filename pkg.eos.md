* [Official GitHub repository](https://github.com/patrikhuber/eos)
* [Hunterized](https://github.com/hunter-packages/eos)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/eos/foo.cpp)

```cmake
hunter_add_package(eos)
find_package(eos CONFIG REQUIRED)
target_link_libraries(... eos::eos)
```