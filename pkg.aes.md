* [Official](https://github.com/kokke/tiny-AES128-C)
* [Hunterized](https://github.com/hunter-packages/aes)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/aes/CMakeLists.txt)

```cmake
hunter_add_package(aes)
find_package(aes CONFIG REQUIRED)
target_link_libraries(... aes::aes)
```
