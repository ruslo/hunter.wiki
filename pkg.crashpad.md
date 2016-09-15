* [Official](https://crashpad.chromium.org/index.html)
* [Hunterized](https://github.com/qedsoftware/crashpad)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/crashpad/foo.cpp)
* Available since [v0.15.22](https://github.com/ruslo/hunter/releases/tag/v0.15.22)
```cmake
hunter_add_package(crashpad)
find_package(crashpad CONFIG REQUIRED)
target_link_libraries(... crashpad::crashpad_client)
```

Use this code in case you want to copy `crashpad_handler` to the directory with `foo` executable:

```cmake
add_custom_command(
    TARGET foo
    PRE_BUILD
    COMMAND
    "${CMAKE_COMMAND}" -E copy
    "$<TARGET_FILE:crashpad::crashpad_handler>"
    "$<TARGET_FILE_DIR:foo>"
)
```