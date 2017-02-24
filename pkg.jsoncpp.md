* [Official](https://github.com/open-source-parsers/jsoncpp)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/jsoncpp/CMakeLists.txt)

```cmake
hunter_add_package(jsoncpp)

find_package(jsoncpp CONFIG REQUIRED)
target_link_libraries(... jsoncpp_lib_static)
```