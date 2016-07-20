* [Official GitHub](https://github.com/dmlc/xgboost)
* [Hunterized](https://github.com/hunter-packages/xgboost)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/xgboost/foo.cpp)

```cmake
hunter_add_package(xgboost)
find_package(xgboost CONFIG REQUIRED)
target_link_libraries(... xgboost::xgboost)
```