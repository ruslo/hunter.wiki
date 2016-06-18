libsodium
==========

* Official Repository: [jedisct1/libsodium](https://github.com/jedisct1/libsodium)
* Hunterized Repository: None

Example
-------

```cmake
hunter_add_package(libsodium)
find_package(libsodium CONFIG REQUIRED)
...
target_link_libraries(... libsodium::libsodium)
```

