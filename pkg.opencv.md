* [Official](https://github.com/Itseez/opencv)
* [Hunterized](https://github.com/hunter-packages/opencv/tree/hunter-2.4.11)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/OpenCV/CMakeLists.txt)
* Available since [v0.8.10](https://github.com/ruslo/hunter/releases/tag/v0.8.10)

##### Usage:
```cmake
hunter_add_package(OpenCV)
find_package(OpenCV REQUIRED)

target_link_libraries(... PRIVATE ${OpenCV_LIBS})
```


##### Qt backend:
Qt backend support for desktop can be enabled by [creating a custom config](https://github.com/hunter-packages/gate/tree/develop#usage-custom-config) with the line:

 ```cmake
hunter_config(OpenCV VERSION ${HUNTER_OpenCV_VERSION} CMAKE_ARGS WITH_QT=YES)
```
