##### GTest

* [Official](https://code.google.com/p/googletest/)
* [Hunter repository](https://github.com/hunter-packages/gtest)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/GTest/CMakeLists.txt)

```cmake
hunter_add_package(GTest)
find_package(GTest CONFIG REQUIRED)

target_link_libraries(foo GTest::main) # GTest::gtest will be linked automatically
target_link_libraries(boo GTest::gtest)
```