##### JsonSpirit
* https://github.com/cierelabs/json_spirit
* https://github.com/hunter-packages/json_spirit/tree/hunter
```cmake
hunter_add_package(JsonSpirit)
find_package(JsonSpirit CONFIG REQUIRED)

target_link_libraries(foo json)
```