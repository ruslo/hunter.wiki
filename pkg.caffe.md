* [Official](https://github.com/BVLC/caffe)
* [Hunterized](https://github.com/hunter-packages/caffe)
* Available since [v0.16.5](https://github.com/ruslo/hunter/releases/tag/v0.16.5)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/caffe/foo.cpp)

```cmake
hunter_add_package(caffe)
find_package(Caffe CONFIG REQUIRED)
target_link_libraries(... caffe)
```

### Notes
* Works only on Linux with minimal set of dependencies (e.g. no CUDA)
* Android port: https://github.com/sh1r0/caffe-android-lib