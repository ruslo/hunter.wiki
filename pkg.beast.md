##### Beast

* [Official](https://github.com/vinniefalco/Beast)
* [Hunterized](https://github.com/hunter-packages/Beast)
* Available since [0.19.9](https://github.com/ruslo/hunter/releases/tag/v0.19.9)

```cmake
hunter_add_package(Beast)
find_package(Beast CONFIG REQUIRED)
target_link_libraries(... Beast::Beast)
```