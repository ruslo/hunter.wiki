##### OpenSSL

* [Official](http://www.openssl.org/)
* [Dev branch](https://github.com/ruslo/hunter/tree/openssl)
* [Versions](https://github.com/ruslo/hunter/blob/master/cmake/projects/OpenSSL/hunter.cmake)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/OpenSSL/CMakeLists.txt)

```cmake
hunter_add_package(OpenSSL)
find_package(OpenSSL REQUIRED)

include_directories("${OPENSSL_INCLUDE_DIR}")
target_link_libraries(... ${OPENSSL_LIBRARIES})
```

### Bugs
* https://github.com/ruslo/hunter/issues/28
* https://github.com/ruslo/hunter/issues/29
* https://github.com/ruslo/hunter/issues/30