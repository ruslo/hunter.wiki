### imshow

* [Official](https://github.com/leonidk/imshow)
* [Hunterized](https://github.com/hunter-packages/imshow)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/imshow/CMakeLists.txt)

```cmake
hunter_add_package(imshow)
find_package(imshow CONFIG REQUIRED)
target_link_libraries(... imshow::imshow)
```