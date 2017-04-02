* [Official](http://zeromq.github.io/zmqpp/)
* [Official GitHub](https://github.com/zeromq/zeromq4-1)
* [Hunterized](https://github.com/hunter-packages/zeromq4-1)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/ZMQPP/CMakeLists.txt)
* Available since [v0.14.7](https://github.com/ruslo/hunter/releases/tag/v0.14.7)
* Added by [Antal Tátrai](https://github.com/tatraian) ([pr-343](https://github.com/ruslo/hunter/pull/343))

```cmake
# This will failed if C++11 is not enabled or not supported.
hunter_add_package(ZMQPP)

find_package(ZMQPP CONFIG REQUIRED)

target_link_libraries(... ZMQPP::zmqpp)
```

### Note
This library requires C++11.

### Bugs
* Currently can be used only on Linux