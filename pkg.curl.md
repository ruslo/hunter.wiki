* [Official](https://github.com/curl/curl)
* [Hunterized](https://github.com/hunter-packages/curl)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/CURL/foo.cpp)

```cmake
hunter_add_package(CURL)
find_package(CURL CONFIG REQUIRED)
target_link_libraries(... CURL::libcurl)
```