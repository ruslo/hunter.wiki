* [Official](https://code.google.com/p/sparsehash/)
* [Hunter](https://github.com/aadityakalsi/sparsehash)

Example:
```cmake
hunter_add_package(sparsehash)
set(SPARSEHASH_INCLUDE_DIRS ${SPARSEHASH_ROOT}/include)

target_include_directories(... ${SPARSEHASH_INCLUDE_DIRS})
```