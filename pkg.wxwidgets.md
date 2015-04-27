* [Official](https://github.com/wxWidgets/wxWidgets)
* [Hunterized](https://github.com/alamaison/wxWidgets)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/wxWidgets/CMakeLists.txt)

```cmake
hunter_add_package(wxWidgets)

find_package(wxWidgets REQUIRED core base)
include(${wxWidgets_USE_FILE})
target_link_libraries(... ${wxWidgets_LIBRARIES})
```

### Issues
* [Add GTK](https://github.com/ruslo/hunter/issues/119)
* [Add OpenGL](https://github.com/ruslo/hunter/issues/120)
* Does it work on OS X? [CMakeified wxWidgets hasn't had its OSX Bakefiles ported](https://github.com/ruslo/hunter/pull/118)