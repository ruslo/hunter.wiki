* http://assimp.org/
* [Official GitHub repo](https://github.com/assimp/assimp)
* [Hunterized](https://github.com/hunter-packages/assimp)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/Assimp/foo.cpp)

```cmake
hunter_add_package(Assimp)
find_package(Assimp CONFIG REQUIRED)
target_link_libraries(... Assimp::assimp)
```