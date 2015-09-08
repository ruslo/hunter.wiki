* [Official](https://github.com/google/glog)

```cmake
hunter_add_package(glog)
find_package(glog CONFIG REQUIRED)
target_link_libraries(... glog)
```

Note that it doesn't work on Android: https://github.com/google/glog/issues/59