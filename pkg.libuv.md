#### libuv

[libuv](http://libuv.org/)

```cmake
# download libuv
hunter_add_package(libuv)

if(NOT EXISTS "${libuv_LICENSES}")
  message(FATAL_ERROR "File not found: ${libuv_LICENSES}")
endif()

message("License: ${libuv_LICENSES}")

find_package(libuv CONFIG REQUIRED)
add_executable(example example.c)

target_link_libraries(example libuv::uv)
```

* [Example CMakeLists.txt](https://github.com/ruslo/hunter/blob/master/examples/libuv/CMakeLists.txt)
* [Example C file](https://github.com/ruslo/hunter/blob/master/examples/libuv/example.c)

#### CI

* Testing branch: https://github.com/ingenue/hunter/tree/pkg.libuv