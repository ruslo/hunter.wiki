* [Official](https://bitbucket.org/eigen/eigen/)

```cmake
hunter_add_package(Eigen)
find_package(Eigen REQUIRED)
target_link_libraries(... Eigen::eigen)
```