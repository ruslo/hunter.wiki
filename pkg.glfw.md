* [Official](http://www.glfw.org/)
* [Official GitHub](https://github.com/glfw/glfw)
* [Hunterized](https://github.com/hunter-packages/glfw)
* [Example](https://github.com/ruslo/hunter/tree/master/examples/glfw)

```cmake
hunter_add_package(glfw)
find_package(glfw3 REQUIRED)
target_link_libraries(... glfw)
```