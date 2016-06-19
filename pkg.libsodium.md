libsodium
==========

* [Official Repository](https://github.com/jedisct1/libsodium)

Example
-------

```cmake
hunter_add_package(libsodium)
find_package(libsodium CONFIG REQUIRED)
...
target_link_libraries(... libsodium::libsodium)
```

