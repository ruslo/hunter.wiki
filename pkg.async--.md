##### Async++

* [Official](https://github.com/Amanieu/asyncplusplus)
* [Hunterized](https://github.com/hunter-packages/asyncplusplus)

```cmake
hunter_add_package(Async++)
find_package(Async++ CONFIG REQUIRED)

target_link_libraries(... Async++::Async++)
```