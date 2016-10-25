* [Official Autobahn](http://autobahn.ws/)
* [Official Autobahn-cpp](http://autobahn.ws/cpp/)
* [Hunterized](https://github.com/hunter-packages/autobahn-cpp)
* [Examples](https://github.com/ruslo/hunter/tree/master/examples/autobahn-cpp)

This is a C++11 library. On Windows only VS14 is supported.

```cmake
set (CMAKE_CXX_STANDARD11)
hunter_add_package(autobahn-cpp)
find_package(autobahn-cpp CONFIG REQUIRED)
target_link_libraries(... autobahn-cpp::autobahn-cpp)
```