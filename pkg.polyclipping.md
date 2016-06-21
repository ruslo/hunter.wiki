* [Official](https://sourceforge.net/projects/polyclipping/)
* [Hunterized](https://github.com/hunter-packages/polyclipping)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/polyclipping/foo.cpp)

```cmake
hunter_add_package(polyclipping)
find_package(polyclipping CONFIG REQUIRED)
target_link_libraries(... polyclipping::polyclipping)
```