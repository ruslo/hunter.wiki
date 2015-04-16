* [Official](https://github.com/headupinclouds/csv-parser-cplusplus)

```cmake
hunter_add_package(CsvParserCPlusPlus)
find_package(CsvParserCPlusPlus CONFIG REQUIRED)
target_link_libraries(... CsvParserCPlusPlus::csv_parser_cplusplus)
```