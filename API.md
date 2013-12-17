### config file
* `config.cmake` in `HUNTER_ROOT` directory
```cmake
include(hunter_config)

hunter_config(boost VERSION 1.52)
hunter_config(gtest VERSION 1.7.0)
hunter_config(gmock CUSTOM /path/to/gmock/install)
```

### use
* `CMakeLists.txt`
```cmake
include("${CMAKE_CURRENT_LIST_DIR}/cmake/HunterGate.cmake")
include(hunter_add_package)

hunter_add_package(gtest)
hunter_add_package(boost COMPONENTS system filesystem)

find_package(GTest REQUIRED) # use downloaded
```
