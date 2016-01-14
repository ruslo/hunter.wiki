* [Official](http://www.postgresql.org/)
* [Hunterized](https://github.com/hunter-packages/PostgreSQL)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/PostgreSQL/CMakeLists.txt)
* Added by [Alexandre Pretyman](https://github.com/pretyman) ([pr-301](https://github.com/ruslo/hunter/pull/301))

```cmake
hunter_add_package(PostgreSQL)
find_package(PostgreSQL REQUIRED)
target_link_libraries(... PostgreSQL::libpq)
```