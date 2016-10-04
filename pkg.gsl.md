* [GitHub mirror](https://github.com/hunter-packages/gsl)
* [Hunterized](https://github.com/hunter-packages/gsl)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/GSL/foo.cpp)

```cmake
hunter_add_package(GSL)
find_package(GSL CONFIG REQUIRED)
target_link_libraries(... GSL::gsl)
```