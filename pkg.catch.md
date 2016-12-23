##### Catch

* [Official](https://github.com/philsquared/Catch)
* [Hunterized](https://github.com/hunter-packages/Catch)
* Available since [v0.17.6](https://github.com/ruslo/hunter/releases/tag/v0.17.6)

```cmake
hunter_add_package(Catch)
find_package(Catch CONFIG REQUIRED)
target_link_libraries(... Catch::Catch)
```