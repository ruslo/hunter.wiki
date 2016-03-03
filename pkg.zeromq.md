* [Official](https://github.com/zeromq/zeromq4-1)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/ZeroMQ/CMakeLists.txt)
* Available since [v0.12.52](https://github.com/ruslo/hunter/releases/tag/v0.12.52)
* Added by [Antal Tátrai](https://github.com/tatraian) ([pr-334](https://github.com/ruslo/hunter/pull/334))
* [Testing branch](https://github.com/ingenue/hunter/branches/all?utf8=%E2%9C%93&query=zeromq)

```cmake
hunter_add_package(ZeroMQ)

find_package(PkgConfig)
set(PKG_CONFIG_USE_CMAKE_PREFIX_PATH ON)
pkg_search_module(ZeroMQ REQUIRED libzmq)

include_directories(${ZeroMQ_INCLUDE_DIRS})
link_directories(${ZeroMQ_LIBRARY_DIRS})

target_link_libraries(... ${ZeroMQ_LIBRARIES})
```

### Bugs
* Tests doesn't work properly on Windows and OSX