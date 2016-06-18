* [Official](https://sourceforge.net/projects/polyclipping/)
* [Hunterized](https://github.com/hunter-packages/polyclipping)

```cmake
hunter_add_package(polyclipping)
find_package(polyclipping CONFIG REQUIRED)
target_link_libraries(... polyclipping::polyclipping)
```