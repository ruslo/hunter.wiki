* [Official](https://github.com/google/glog)
* [Hunterized](https://github.com/hunter-packages/glog)
* Maintainer: https://github.com/NeroBurner

```cmake
hunter_add_package(glog)
find_package(glog CONFIG REQUIRED)
target_link_libraries(... glog::glog)
```

### Until Hunter 0.17.15
```cmake
hunter_add_package(glog)
find_package(glog CONFIG REQUIRED)
target_link_libraries(... glog)
```

Note that it doesn't work on Android: https://github.com/google/glog/issues/59