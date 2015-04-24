### MODULE vs. CONFIG

Usually package can be added to project using one of the `Find<Package>.cmake` standard CMake modules, e.g. [Boost](http://www.cmake.org/cmake/help/v3.2/module/FindBoost.html):

```cmake
set(Boost_USE_STATIC_LIBS ON)
find_package(Boost REQUIRED ...)
if(WIN32)
  add_definitions(-DBOOST_ALL_NO_LIB=1)
  add_definitions(${Boost_LIB_DIAGNOSTIC_DEFINITIONS})
endif()

include_directories(${Boost_INCLUDE_DIRS})
add_executable(foo foo.cc)
target_link_libraries(foo ${Boost_LIBRARIES})
```

If package installed by CMake-config mode all this code can be substituded with literally two lines (e.g. [ZLIB](https://github.com/ruslo/hunter/wiki/pkg.zlib)):
```cmake
find_package(ZLIB CONFIG REQUIRED)
target_link_libraries(... ZLIB::zlib)
    # include dirs (ZLIB_INCLUDE_DIRS) added automatically
    # definitions (ZLIB_DEFINITIONS, if will be introduced in future) added automatically too
```
effectively this will add new [imported](http://www.cmake.org/cmake/help/v3.2/command/add_library.html?highlight=imported#imported-libraries) target `ZLIB::zlib` to your project.

* [Documentation](http://www.cmake.org/cmake/help/v3.0/manual/cmake-packages.7.html#config-file-packages)
* [Stackoverflow question](http://stackoverflow.com/a/20857070/2288008)

### Relocation challenge

Note that when your dependency is found by `Find<Package>.cmake` and then installed with CMake config, public libraries linked with hardcoded paths. For instance:

```cmake
# CMakeLists.txt
find_package(Boost REQUIRED system)
target_link_libraries(foo PUBLIC ${Boost_LIBRARIES})
```

```bash
> cmake --build _builds --target install
Install the project...
-- Install configuration: "Release"
...
-- Installing: /<install-prefix>/lib/cmake/<package>/<package>Targets.cmake
-- Installing: /<install-prefix>/lib/cmake/<package>/<package>Targets-release.cmake
```
```bash
> grep -i boost /<install-prefix>/lib/cmake/<package>/<package>Targets.cmake
  INTERFACE_LINK_LIBRARIES "/<install-prefix>/lib/libboost_system-mt.a"
```

The bad thing about this is that when you pack your code and try to use it on another machine there will be no such directory like `/<install-prefix>/lib/`. Solution to this problem is to use config-mode imported targets:
```cmake
# CMakeLists.txt
find_package(ZLIB CONFIG REQUIRED)
target_link_libraries(... PUBLIC ZLIB::zlib)
```

```cmake
# <package>Config.cmake.in
# template file that will be installed with your library
# i.e. user don't need to call find_package(ZLIB) explicitly
find_dependency(ZLIB)
...
```

```bash
> cmake --build _builds --target install
> grep -i zlib /<install-prefix>/lib/cmake/<package>/<package>Targets.cmake
  INTERFACE_LINK_LIBRARIES "ZLIB::zlib"
```

As you can see now hardcoded path go away and [find_dependency](http://www.cmake.org/cmake/help/v3.2/module/CMakeFindDependencyMacro.html) command will find new location with new paths when package will be moved to machine with different `<install-prefix>`. Target `ZLIB::zlib` will be linked automatically on `find_package`:

```cmake
# User's CMakeLists.txt
find_package(<package> CONFIG REQUIRED)

# find_package(ZLIB CONFIG REQUIRED) # not needed!
# target_link_libraries(... ZLIB::zlib) # not needed!

target_link_libraries(... <package>::<imported-target>)
# add ZLIB::zlib automatically with new <prefix-path>
```

Note that Hunter do downloads transitively too:
```cmake
hunter_add_package(<package>)
# hunter_add_package(ZLIB) # not needed!

find_package(<package> CONFIG REQUIRED)
target_link_libraries(... <package>::<imported-target>)
```

### CMake

There are quite a lot of boilerplate code you need to add, but the core of feature is this two lines (`Foo` is the project, `boo` is the target):
```cmake
install(TARGETS boo EXPORT FooTargets ...) # FooTarget.cmake now know about boo
install(EXPORT FooTargets ...) # install FooTarget.cmake
```

Next see real examples to run and documenation:

* [CMake documentation](http://www.cmake.org/cmake/help/v3.2/manual/cmake-packages.7.html#creating-packages)
* [Example](https://github.com/forexample/package-example)
* [Header-only library example](https://github.com/ruslo/leathers/blob/master/CMakeLists.txt) (see `install` section)