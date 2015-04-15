```
_Base/
+-- <Hunter-ID>/
|   |   SHA1
|   +-- <Config-ID>/
|       |   SHA1
|       |   config.cmake
|       +-- <Toolchain-ID>/
|           |   cmake.lock
|           |   SHA1
|           |   toolchain.info
|           +-- Install/
|           +-- Build/
|               +-- <Package>/
|                   |   DONE
|                   |   CMakeLists.txt
|                   +-- Build/
|                   +-- <Component>/
|                       |   DONE
|                       |   CMakeLists.txt
|                       +-- Build/
+-- Download/
    +-- <Package>/
        +-- <version>/
            +-- <Archive-ID>/
                |   cmake.lock
                |   SHA1
                |   <Package>-*.tar.gz
                |   DONE
                +-- Unpacked/
```