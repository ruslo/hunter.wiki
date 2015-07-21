* [Hunterized](https://github.com/hunter-packages/szip)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/szip/CMakeLists.txt)

```cmake
hunter_add_package(szip)
find_package(szip REQUIRED)

target_link_libraries(... szip::szip)
```