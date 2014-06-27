##### GTest
* https://github.com/hunter-packages/gtest
```cmake
hunter_add_package(GTest)
find_package(GTest CONFIG REQUIRED)

target_link_libraries(foo GTest::main) # GTest::gtest will be linked automatically
target_link_libraries(boo GTest::gtest)
```

##### CppNetlib.Uri
* https://github.com/hunter-packages/uri/tree/hunter
```cmake
hunter_add_package(CppNetlibUri)
find_package(CppNetlibUri CONFIG REQUIRED)

target_link_libraries(foo network-uri)
```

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
* To build boost shared libs create [toolchain](https://github.com/ruslo/polly) with `HUNTER_ENABLE_BOOST_SHARED` option `ON`

##### JsonSpirit
* https://github.com/cierelabs/json_spirit
* https://github.com/hunter-packages/json_spirit/tree/hunter
```cmake
hunter_add_package(JsonSpirit)
find_package(JsonSpirit CONFIG REQUIRED)

target_link_libraries(foo json)
```