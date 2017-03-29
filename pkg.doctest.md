##### doctest

* [Official](https://github.com/onqtam/doctest)
* [Hunterized](https://github.com/piribes/doctest)
* Available since [v0.18.29](https://github.com/ruslo/hunter/releases/tag/v0.18.29)

```cmake
hunter_add_package(doctest)
find_package(doctest CONFIG REQUIRED)
target_link_libraries(... doctest::doctest)
```