* [Official](https://bitbucket.org/eigen/eigen/)
* [Hunterized](https://github.com/hunter-packages/eigen)

```cmake
hunter_add_package(Eigen)
find_package(Eigen REQUIRED)
target_link_libraries(... Eigen::eigen)
```