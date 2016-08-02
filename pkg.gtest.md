### GTest

* [Official](https://code.google.com/p/googletest/)
* [Hunterized](https://github.com/hunter-packages/googletest) ([old repo](https://github.com/hunter-packages/gtest))
* [Dev branch](https://github.com/ruslo/hunter/tree/gtest)
* [Versions](https://github.com/ruslo/hunter/blob/master/cmake/projects/GTest/hunter.cmake)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/GTest/CMakeLists.txt)
* Added by [Knitschi](https://github.com/Knitschi) ([pr-306](https://github.com/ruslo/hunter/pull/306))

```cmake
hunter_add_package(GTest)
find_package(GTest CONFIG REQUIRED)

target_link_libraries(foo GTest::main) # GTest::gtest will be linked automatically
target_link_libraries(boo GTest::gtest)
```

##### Bugs
* Cygwin GCC build failed with `c++11` flag

### GMock

* Available since [v0.12.42](https://github.com/ruslo/hunter/releases/tag/v0.12.42)

For package versions 1.8.0-hunter-p1 and higher the package also includes GMock.
When finding the GMock package GTest is automatically included.
Note that package version 1.8.0-hunter-p1 does **not** support the **MinGW** and **Visual Studio 2005** toolchains, so GMock is not available in these cases.

```cmake
hunter_add_package(GTest)
find_package(GMock CONFIG REQUIRED)

# GMock::gmock and GTest::main will be linked automatically
target_link_libraries(foo GMock::main) 
```