##### Boost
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

#### Bugs
* https://github.com/ruslo/hunter/issues/26
* https://github.com/ruslo/hunter/issues/25
* https://github.com/ruslo/hunter/issues/27
* https://svn.boost.org/trac/boost/ticket/10910 (workaround: set additional `armv7`, i.e. when `arm64` build alone - result will be universal library `armv7` + `arm64`)