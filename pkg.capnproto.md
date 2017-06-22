* [Official](https://capnproto.org/)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/CapnProto/CMakeLists.txt)
* Available since [v0.18.49](https://github.com/ruslo/hunter/releases/tag/v0.18.49)

```cmake
hunter_add_package(CapnProto)

find_package(CapnProto CONFIG REQUIRED)
target_link_libraries(... CapnProto::capnp)
```
