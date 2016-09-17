* [Official](https://github.com/g-truc/glm)
* [Hunterized](https://github.com/hunter-packages/glm)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/glm/core_func_common.cpp)

```cmake
hunter_add_package(glm)
find_package(glm REQUIRED)
target_link_libraries(... PRIVATE glm)
```