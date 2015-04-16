* [Official](https://github.com/headupinclouds/csv-parser-cplusplus)
* Available since [v0.8.9](https://github.com/ruslo/hunter/releases/tag/v0.8.9)

```cmake
hunter_add_package(CsvParserCPlusPlus)
find_package(CsvParserCPlusPlus CONFIG REQUIRED)
target_link_libraries(... CsvParserCPlusPlus::csv_parser_cplusplus)
```