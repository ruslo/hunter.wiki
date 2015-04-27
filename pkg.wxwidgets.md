* [Official](https://github.com/wxWidgets/wxWidgets)
* [Hunterized](https://github.com/alamaison/wxWidgets)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/wxWidgets/CMakeLists.txt)

```cmake
hunter_add_package(wxWidgets)

find_package(wxWidgets REQUIRED core base)
include(${wxWidgets_USE_FILE})
target_link_libraries(... ${wxWidgets_LIBRARIES})
```