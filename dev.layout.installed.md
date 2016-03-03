```
_Base/
+- <Hunter-ID>/
|  |  cmake.lock
|  |  SHA1
|  |  DONE
|  +- <Config-ID>/
|     |  cmake.lock
|     |  SHA1
|     |  DONE
|     |  config.cmake
|     +- <Toolchain-ID>/
|        |  cmake.lock
|        |  SHA1
|        |  DONE
|        |  toolchain.info
|        |  cache.cmake
|        +- Install/
|        +- Build/
|           +- <Package>/
|              |  DONE
|              |  CMakeLists.txt
|              |  toolchain.cmake
|              |  args.cmake
|              |  cache.sha1
|              |  types.info
|              |  internal_deps.id
|              +- Source/
|              +- Build/
|              +- Install/
|              +- Dependencies/
|              |  +- <Package>/
|              |     |  __dep
|              |     +- <Component>/
|              |        |  __dep
|              +- __<Component>/
|                 |  DONE
|                 |  CMakeLists.txt
|                 |  toolchain.cmake
|                 |  args.cmake
|                 |  cache.sha1
|                 |  types.info
|                 |  internal_deps.id
|                 +- Source/
|                 +- Build/
|                 +- Install/
|                 +- Dependencies/
+- Download/
|  +- <Package>/
|  |  +- <version>/
|  |     +- <Archive-ID>/
|  |        |  cmake.lock
|  |        |  SHA1
|  |        |  DONE
|  |        |  <Package>.tar.bz2
|  +- Hunter/
|     +- <version>/
|        +- <Hunter-ID>/
|           |  cmake.lock
|           |  SHA1
|           |  DONE
|           |  CMakeLists.txt
|           |  <Package>.tar.bz2
|           +- Build/
|           +- Unpacked/
+-- Cache/
    +- raw/
       +- <cache>.tar.bz2
    +- meta/
       +- <toolchain-id>/
          |  toolchain.info
          +- <Package>/
             +- <__Component>/
                +- <version>/
                   +- <Archive-ID>/
                      +- <Args-ID>/
                         |  args.cmake
                         +- <Types-ID>/
                            |  types.info
                            +- <Internal-Deps-ID>/
                               |  internal_deps.id
                               |  basic-deps.info
                               |  basic-deps.DONE
                               +- <Deps-ID>/
                                  |  cache.sha1
                                  |  deps.info
                                  |  DONE
                                  |  SHA1
                                  |  CACHE.DONE
                                  |  from.server

```