##### Catch

* [Official](https://github.com/philsquared/Catch)
* [Hunterized](https://github.com/hunter-packages/Catch)

```cmake
hunter_add_package(Catch)
find_package(Catch CONFIG REQUIRED)
target_link_libraries(... Catch::Catch)
```