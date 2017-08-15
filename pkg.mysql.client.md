* [Official](http://dev.mysql.com/downloads/connector/cpp/)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/MySQL-client/CMakeLists.txt)
* Available since [v0.12.51](https://github.com/ruslo/hunter/releases/tag/v0.12.51)
* Added by [Alexandre Pretyman](https://github.com/pretyman) ([pr-316](https://github.com/ruslo/hunter/pull/316))

```cmake
hunter_add_package(MySQL-client)
find_package(MySQL-client REQUIRED)
target_link_libraries(... "MySQL::libmysql")
```


pre Hunter v0.19.58 use the below
```cmake
hunter_add_package(MySQL-client)
find_package(MySQL-client REQUIRED)
target_link_libraries(... "MySQL::client")
```