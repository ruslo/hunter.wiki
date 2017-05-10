* [Official](https://github.com/Cylix/tacopie)
* [Official github fork](https://github.com/Cylix/tacopie)
* [Hunterized](https://github.com/hunter-packages/tacopie)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/tacopie/CMakeLists.txt)
* Available since [v0.18.50](https://github.com/ruslo/hunter/releases/tag/v0.18.50)

```cmake
hunter_add_package(tacopie)
find_package(tacopie CONFIG REQUIRED)
target_link_libraries(... tacopie::tacopie)
```