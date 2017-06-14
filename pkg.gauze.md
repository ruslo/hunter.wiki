### Gauze

* [Official](https://github.com/hunter-packages/gauze)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/gauze/CMakeLists.txt)

```cmake
hunter_add_package(gauze)
find_package(gauze CONFIG REQUIRED)
gauze_add_test(NAME foo COMMAND foo)
```