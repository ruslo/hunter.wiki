* [hunter_pick_scheme](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_pick_scheme)
* [hunter_config](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_config)
* [hunter_cacheable](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_cacheable)

### hunter_pick_scheme

* [Source](https://github.com/ruslo/hunter/blob/master/cmake/modules/hunter_pick_scheme.cmake)
* [Example](https://github.com/ruslo/hunter/blob/master/cmake/projects/OpenSSL/hunter.cmake)

This command used to pick a [download scheme](https://github.com/ruslo/hunter/wiki/Download-schemes) for current project and called before `hunter_download` in `project/<ProjectName>/hunter.cmake` module:

```cmake
hunter_pick_scheme(
    DEFAULT default_scheme_name # this scheme will be used by default
    COMBINED combined_scheme_name # this scheme will be used for multi-configuration generators
    IPHONEOS ios_scheme_name # this scheme will be used to build for iOS platform
    WINDOWS windows_scheme # this scheme will be used on windows
)
```

Examples:

```cmake
# This is regular cmake project
hunter_pick_scheme(
    DEFAULT url_sha1_release_debug
    COMBINED url_sha1_combined_release_debug
)
```

```cmake
# This is no-install (unpack only) project
hunter_pick_scheme(DEFAULT url_sha1_no_install)
```

```cmake
# Boost bjam 
hunter_pick_scheme(
    DEFAULT url_sha1_boost_library
    IPHONEOS url_sha1_boost_ios_library
)
```

```cmake
# OpenSSL
hunter_pick_scheme(
    DEFAULT url_sha1_openssl
    IPHONEOS url_sha1_openssl_ios
    WINDOWS url_sha1_openssl_windows
)
```

### hunter_config

* [Source](https://github.com/ruslo/hunter/blob/master/cmake/modules/hunter_config.cmake)
* [Example](https://github.com/ruslo/hunter/blob/master/cmake/configs/default.cmake)
* [Usage example](https://github.com/ruslo/hunter/wiki/example.custom.config.id)

This command will choose which version of package to build exactly:

```cmake
hunter_config(
    <PackageName>
    VERSION 1.2.8-hunter # Version from "project/<ProjectName>/hunter.cmake"
    CMAKE_ARGS OPTION1=OFF OPTION2=ON # Arguments that will be forwarded to CMake build command (optional)
)
```

`OPTION1=OFF` and `OPTION2=ON` will be used to build your third-party package. This is similar to [ExternalProject_Add][1] command sub-option `CMAKE_ARGS`. In the case above Hunter-engine will build this package something like this:
```bash
> cmake -H. -B_builds -DOPTION1=OFF -DOPTION2=ON
> cmake --build _builds --target install
```

### hunter_cacheable

This command will give permission to package so it can be saved in cache. Usually each root `<hunter-id>/<config-id>/<toolchain-id>` directory can be shared between unlimited number of projects but need to build from scratch every time. Binary cache allow to save builds in cache directory and share this cache between several `<hunter-id>/<config-id>/<toolchain-id>` roots. Note that all dependencies of this package and the package itself must be [relocatable](https://github.com/ruslo/hunter/wiki/usr.adding.new.package#important).

```cmake
hunter_cacheable(TIFF)
hunter_download(PACKAGE_NAME TIFF)
```

Messages in logs:
* successful build of cacheable package:
```
-- [hunter] Cache saved: /.../.hunter/_Base/Cache/raw/752c8b96f5613ee865c0cda5f3306d67e463a977.tar.bz2
```
* successful cache look-up (reuse/unpacked from cache):
```
-- [hunter] Cache HIT: GTest
```

[1]: http://www.cmake.org/cmake/help/v3.0/module/ExternalProject.html