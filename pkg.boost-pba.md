### boost-pba

* [Hunterized](https://github.com/hunter-packages/boost-pba)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/boost-pba/CMakeLists.txt)

```cmake
hunter_add_package(boost-pba) 
find_package(boost-pba CONFIG REQUIRED)
target_link_libraries(... boost-pba::boost-pba)
```