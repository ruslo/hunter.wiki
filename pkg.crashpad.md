* [Official](https://crashpad.chromium.org/index.html)
* [Hunterized](https://github.com/qedsoftware/crashpad)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/crashpad/foo.cpp)

```cmake
hunter_add_package(crashpad)
find_package(crashpad CONFIG REQUIRED)
target_link_libraries(... crashpad::crashpad_client)
```