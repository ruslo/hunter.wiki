##### Async++

* [Official](https://github.com/Amanieu/asyncplusplus)
* [Hunterized](https://github.com/hunter-packages/asyncplusplus)
* Available since [v0.12.28](https://github.com/ruslo/hunter/releases/tag/v0.12.28)
* Added by [Andrei Laphin](https://github.com/alapshin) ([pr-268](https://github.com/ruslo/hunter/pull/268))

```cmake
hunter_add_package(Async++)
find_package(Async++ CONFIG REQUIRED)

target_link_libraries(... Async++::Async++)
```