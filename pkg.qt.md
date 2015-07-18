* [Official](http://qt.io)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/qt-widgets/CMakeLists.txt)
* Available since [v0.12.0](https://github.com/ruslo/hunter/releases/tag/v0.12.0)

#### Usage

Qt splitted into the [components](https://github.com/ruslo/hunter/tree/develop/cmake/projects/Qt). Each component install corresponding `Qt5*Config.cmake` and libraries.

Examples:

```cmake
hunter_add_package(Qt)
# same as: hunter_add_package(Qt COMPONENTS qtbase)

find_package(Qt5Concurrent REQUIRED)
find_package(Qt5Core REQUIRED)
find_package(Qt5Gui REQUIRED)
find_package(Qt5Network REQUIRED)
find_package(Qt5OpenGL REQUIRED)
find_package(Qt5OpenGLExtensions REQUIRED)
find_package(Qt5PrintSupport REQUIRED)
find_package(Qt5Sql REQUIRED)
find_package(Qt5Test REQUIRED)
find_package(Qt5Widgets REQUIRED)
find_package(Qt5Xml REQUIRED)
```

```cmake
hunter_add_package(Qt COMPONENTS qtxmlpatterns)
find_package(Qt5XmlPatterns REQUIRED)
```

``` cmake
hunter_add_package(Qt COMPONENTS qtlocation)
find_package(Qt5Positioning REQUIRED)
```

#### Note

Note that static build requires some extra libraries to link (static build is the Hunter's default). See [example](https://github.com/ruslo/hunter/blob/develop/examples/qt-widgets/CMakeLists.txt) for some hints.