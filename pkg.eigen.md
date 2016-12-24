* [Official](https://bitbucket.org/eigen/eigen/)
* [Hunterized](https://github.com/hunter-packages/eigen)

```cmake
hunter_add_package(Eigen)
find_package(Eigen REQUIRED)
target_link_libraries(... Eigen::eigen)
```

### For Hunter v0.17.5 (reverted now)

```cmake
hunter_add_package(Eigen)
find_package(Eigen3 CONFIG REQUIRED)
target_link_libraries(... Eigen3::Eigen)
```