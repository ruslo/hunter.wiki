* [Official](https://github.com/kimkulling/openddl-parser)
* [Hunterized](https://github.com/hunter-packages/openddl-parser)

```cmake
hunter_add_package(openddlparser)
find_package(openddlparser CONFIG REQUIRED)
target_link_libraries(... openddlparser::openddl_parser)
```