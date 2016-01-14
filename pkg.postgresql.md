* [Official](http://www.postgresql.org/)
* [Hunterized](https://github.com/hunter-packages/PostgreSQL)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/PostgreSQL/CMakeLists.txt)
* Available since [v0.12.35](https://github.com/ruslo/hunter/releases/tag/v0.12.35)
* Added by [Alexandre Pretyman](https://github.com/pretyman) ([pr-301](https://github.com/ruslo/hunter/pull/301))

```cmake
hunter_add_package(PostgreSQL)
find_package(PostgreSQL REQUIRED)
target_link_libraries(... PostgreSQL::libpq)
```

Ubuntu workarounds for missing dependencies (See [pr-301](https://github.com/ruslo/hunter/pull/301)):
```
> sudo apt-get install libreadline-dev
> sudo apt-get install bison
> sudo apt-get install flex
```