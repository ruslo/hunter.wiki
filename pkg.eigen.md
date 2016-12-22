* [Official](https://bitbucket.org/eigen/eigen/)

```cmake
hunter_add_package(Eigen)
find_package(Eigen3 CONFIG REQUIRED)
target_link_libraries(... Eigen3::Eigen)
```

### For versions of Hunter lesser than v.0.17.5
* [Hunterized](https://github.com/hunter-packages/eigen)

```cmake
hunter_add_package(Eigen)
find_package(Eigen REQUIRED)
target_link_libraries(... Eigen::eigen)
```