* [Official](https://github.com/hbristow/cvmatio)
* [Hunterized](https://github.com/hunter-packages/cvmatio)

```cmake
hunter_add_package(cvmatio)
find_package(cvmatio CONFIG REQUIRED)
target_link_libraries(... cvmatio::cvmatio)
```