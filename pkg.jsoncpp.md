* [Official](https://github.com/open-source-parsers/jsoncpp)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/jsoncpp/CMakeLists.txt)
* Available since [v0.17.19](https://github.com/ruslo/hunter/releases/tag/v0.17.19)

```cmake
hunter_add_package(jsoncpp)

find_package(jsoncpp CONFIG REQUIRED)
target_link_libraries(... jsoncpp_lib_static)
```