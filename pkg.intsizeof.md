* [Official](https://github.com/ruslo/intsizeof)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/intsizeof/CMakeLists.txt)

```cmake
hunter_add_package(intsizeof)
find_package(intsizeof CONFIG REQUIRED)
target_link_libraries(... PUBLIC intsizeof::intsizeof)
```