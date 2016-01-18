* [Official](http://www.codesynthesis.com/products/odb/download.xhtml)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/odb-pgsql/CMakeLists.txt)
* Available since [v0.12.37](https://github.com/ruslo/hunter/releases/tag/v0.12.37)
* Added by [Alexandre Pretyman](https://github.com/pretyman) ([pr-307](https://github.com/ruslo/hunter/pull/307))

```cmake
hunter_add_package(odb-pgsql)
find_package(odb COMPONENTS pgsql)

target_link_libraries(... odb::pgsql)
```