* [Official](https://github.com/hunter-packages/QtQmlManager)
* [Example](https://github.com/hunter-packages/QtQmlManager/blob/master/example/CMakeLists.txt)

```cmake
hunter_add_package(QtQmlManager)
list(APPEND CMAKE_MODULE_PATH "${QTQMLMANAGER_ROOT}/cmake")
include(QtCopyQmlTo)

QtCopyQmlTo(${qml_dir})
```