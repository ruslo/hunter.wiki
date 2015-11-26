* [hunter_pick_scheme](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_pick_scheme)
* [hunter_config](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_config)
* [hunter_cacheable](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_cacheable)
* [hunter_download](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_download)
* [hunter_fatal_error](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_fatal_error)
* [hunter_internal_error](https://github.com/ruslo/hunter/wiki/dev.modules#hunter_internal_error)

### hunter_pick_scheme

* [Source](https://github.com/ruslo/hunter/blob/master/cmake/modules/hunter_pick_scheme.cmake)
* [Example](https://github.com/ruslo/hunter/blob/master/cmake/projects/OpenSSL/hunter.cmake)

This command used to pick a [build scheme](https://github.com/ruslo/hunter/wiki/dev.build.schemes) for current project and called before `hunter_download` in `project/<ProjectName>/hunter.cmake` module:

```cmake
hunter_pick_scheme(
    DEFAULT default_scheme_name # this scheme will be used by default
    IPHONEOS ios_scheme_name # this scheme will be used to build for iOS platform
    WINDOWS windows_scheme # this scheme will be used on windows
)
```

Examples:

```cmake
# This is regular cmake project
hunter_pick_scheme(DEFAULT url_sha1_cmake)
```

```cmake
# This is no-install (unpack only) project
hunter_pick_scheme(DEFAULT url_sha1_unpack)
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
# cmake/project/TIFF/hunter.cmake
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
-- [hunter] Cache HIT: TIFF
```

### hunter_download

* [Source](https://github.com/ruslo/hunter/blob/develop/cmake/modules/hunter_download.cmake)
* Usage examples:
 * [PACKAGE_NAME](https://github.com/ruslo/hunter/blob/71daf403edd1cc870452ae7bf5c8e873c6d6398c/cmake/projects/GTest/hunter.cmake#L138)
 * [PACKAGE_COMPONENT](https://github.com/ruslo/hunter/blob/71daf403edd1cc870452ae7bf5c8e873c6d6398c/cmake/projects/Boost/atomic/hunter.cmake#L20)
 * [PACKAGE_DEPENDS_ON](https://github.com/ruslo/hunter/blob/71daf403edd1cc870452ae7bf5c8e873c6d6398c/cmake/projects/LLVM/hunter.cmake#L76)
 * [PACKAGE_INTERNAL_DEPS_ID](https://github.com/ruslo/hunter/blob/71daf403edd1cc870452ae7bf5c8e873c6d6398c/cmake/projects/Qt/qt3d/hunter.cmake#L14)

Final stage of adding package to the project. This command will read all package related variables and start the real download/build (or cache unpack) instructions. Name of package and component set by `PACKAGE_NAME` and `PACKAGE_COMPONENT`.

Option `PACKAGE_DEPENDS_ON` used to register dependency explicitly (this is a workaround for non-hunterized packages). Note that dependencies tracked automatically in Hunter. Also note that this will only register dependency without downloading it and in fact used only for unpacking archives of `Cache` directory.

Option `PACKAGE_INTERNAL_DEPS_ID` is an identifier of internal files that build the package (like build scheme or additional scripts). Usually there is no need to set this variable, take a look at this issues if you want to understand the meaning of it: [binaries cache](https://github.com/ruslo/hunter/issues/74) and [correct reusing of cache directory](https://github.com/ruslo/hunter/issues/194).

### hunter_fatal_error

Wrapper for the `message(FATAL_ERROR ...)` command. Message marked as one from Hunter by adding prefix
`[hunter ** FATAL ERROR **]`. Additionally current module directory printed. This command expects `WIKI` argument which will link to the page with detailed description of the problem. For example:
```cmake
hunter_fatal_error(
    "Please set hunter_add_package *after* project command"
    WIKI "error.hunteraddpackage.after.project"
)
```
will convert
* `error.hunteraddpackage.after.project`

to
* `https://github.com/ruslo/hunter/wiki/error.hunteraddpackage.after.project` (real [link](https://github.com/ruslo/hunter/wiki/error.hunteraddpackage.after.project))

### hunter_internal_error

Wrapper for the `message(FATAL_ERROR ...)`. Some internal unrecoverable error.

[1]: http://www.cmake.org/cmake/help/v3.0/module/ExternalProject.html