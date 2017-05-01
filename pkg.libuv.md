#### libuv

* [Official](http://libuv.org/)
* [Testing branch](https://github.com/ingenue/hunter/tree/pkg.libuv)
* [Example CMakeLists.txt](https://github.com/ruslo/hunter/blob/master/examples/libuv/CMakeLists.txt)
* [Example C file](https://github.com/ruslo/hunter/blob/master/examples/libuv/example.c)

```cmake
hunter_add_package(libuv)
find_package(libuv CONFIG REQUIRED)
target_link_libraries(... libuv::uv)
```