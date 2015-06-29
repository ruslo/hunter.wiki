##### rabbitmq-c

* [Official](https://github.com/alanxz/rabbitmq-c)
* [Hunterized](https://github.com/oliverdaniell/rabbitmq-c/tree/hunter)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/rabbitmq-c/CMakeLists.txt)

```cmake
hunter_add_package(rabbitmq-c)
find_package(rabbitmq-c REQUIRED)
target_link_libraries(... rabbitmq-c::rabbitmq-static)
```