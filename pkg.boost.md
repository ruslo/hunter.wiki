#### Boost
```cmake
# Header-only libraries
hunter_add_package(Boost)
find_package(Boost CONFIG REQUIRED)
target_link_libraries(... Boost::boost)
```

```cmake
hunter_add_package(Boost COMPONENTS system filesystem)
find_package(Boost CONFIG REQUIRED system filesystem)
target_link_libraries(... Boost::system Boost::filesystem)
```

#### Compatibility mode
```cmake
set(Boost_USE_STATIC_LIBS ON)
find_package(Boost REQUIRED ...)
if(MSVC)
  add_definitions(-DBOOST_ALL_NO_LIB=1)
endif()

# Detect iOS build
string(COMPARE EQUAL "${CMAKE_OSX_SYSROOT}" "iphoneos" is_ios)
if(is_ios)
  # Strange iOS alignment(?) bug (TODO)
  target_compile_definitions(sober PUBLIC BOOST_SP_NO_SYNC)
endif()
```

#### CMake options

CMake options can be passed to boost build using `CMAKE_ARGS` feature (see [customization](https://github.com/ruslo/hunter/wiki/example.custom.config.id#custom-cmake-options)). Options of special form `<COMPONENT-UPPERCASE>_<OPTION>=<VALUE>` will be added to `b2` as `-s <OPTION>=<VALUE>` while building component <COMPONENT>. For example:

```cmake
hunter_config(Boost VERSION ... CMAKE_ARGS IOSTREAMS_NO_BZIP2=1)
# add NO_BZIP2=1 to the b2 build of iostreams library, i.e. `b2 -s NO_BZIP2=1`
```
* http://www.boost.org/doc/libs/1_57_0/libs/iostreams/doc/index.html?path=7

#### Bugs
* https://github.com/ruslo/hunter/issues/26
* https://github.com/ruslo/hunter/issues/25
* https://github.com/ruslo/hunter/issues/27
* https://svn.boost.org/trac/boost/ticket/10910 (workaround: set additional `armv7`, i.e. when `arm64` build alone - result will be universal library `armv7` + `arm64`)