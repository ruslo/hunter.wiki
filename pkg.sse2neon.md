### sse2neon

* [Hunterized](https://github.com/hunter-packages/sse2neon)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/sse2neon/CMakeLists.txt)

```cmake
hunter_add_package(sse2neon)
find_package(sse2neon CONFIG REQUIRED)
target_link_libraries(... sse2neon::sse2neon)
```