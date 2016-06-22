* http://rapidjson.org/
* [GitHub official](https://github.com/miloyip/rapidjson)
* [Hunterized](https://github.com/hunter-packages/rapidjson) (TODO: use official fork)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/rapidjson/condense.cpp)

```cmake
hunter_add_package(RapidJSON)
find_package(rapidjson CONFIG REQUIRED)
target_link_libraries(... rapidjson::rapidjson)
```