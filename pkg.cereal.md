* [Official](https://github.com/USCiLab/cereal)
* [Hunterized](https://github.com/headupinclouds/cereal)

```cmake
hunter_add_package(cereal)
find_package(cereal CONFIG REQUIRED)
target_link_libraries(... cereal::cereal)
```