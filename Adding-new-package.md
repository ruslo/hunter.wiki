If package is CMake project which installed using `cmake --build <dir> --target install` then
adding is pretty easy. Otherwise new download scheme need to be [add]
(https://github.com/ruslo/hunter/wiki/Adding-new-package-%28custom-download-scheme%29).

### Test it manually
```bash
> wget https://github.com/forexample/example-A/archive/v1.0.1.tar.gz
> openssl sha1 v1.0.1.tar.gz 
SHA1(v1.0.1.tar.gz)= 48179067d11828dc347f98fc148654f88766529d
> tar xf v1.0.1.tar.gz
> cd example-A-1.0.1/
> cmake -H. -B_builds -DCMAKE_INSTALL_PREFIX=`pwd`/_install
> cmake --build _builds/ --target install
> ls _install/*
_install/libexample_A.a

_install/example_A:
foo.hpp
```

### Test it using ExternalProject_Add
```bash
> cat CMakeLists.txt
cmake_minimum_required(VERSION 2.8)

include(ExternalProject) # ExternalProject_Add

ExternalProject_Add(
    Example
    URL
    https://github.com/forexample/example-A/archive/v1.0.1.tar.gz
    URL_HASH SHA1=48179067d11828dc347f98fc148654f88766529d
    CMAKE_ARGS
    "-DCMAKE_INSTALL_PREFIX=${CMAKE_CURRENT_LIST_DIR}/_install"
)
> cmake -H. -B_builds
> cmake --build _builds/
> ls _install/*
_install/libexample_A.a

_install/example_A:
foo.hpp
```

### Add new package
First, new `hunter.cmake` file need to be added to `projects` directory
```bash
> cd ${HUNTER_ROOT}
> mkdir cmake/projects/Example
> cat cmake/projects/Example/hunter.cmake
if(DEFINED HUNTER_CMAKE_PROJECTS_EXAMPLE_HUNTER_CMAKE)
  return()
else()
  set(HUNTER_CMAKE_PROJECTS_EXAMPLE_HUNTER_CMAKE 1)
endif()

include(hunter_add_version)
include(hunter_add_version_start)
include(hunter_download)
include(hunter_pick_scheme)
include(hunter_add_package)

# Add dependencies.
# If project "Foo" depends on other external project "Boo", dependent project "Boo" need to be add not only
# because "Foo" use installed "Boo"'s libraries (they will be installed when "Foo" build anyway), but
# mainly because other projects need to see `BOO_ROOT` variable to use in `find_package` commands.
hunter_add_package(Boo)

# Print version from 'config.cmake' trying to download
hunter_add_version_start(Example)

# List of versions here...
hunter_add_version(
    PACKAGE_NAME
    Example
    VERSION
    "1.0.1"
    URL
    "https://github.com/forexample/example-A/archive/v1.0.1.tar.gz"
    SHA1
    48179067d11828dc347f98fc148654f88766529d
)

hunter_add_version(
    PACKAGE_NAME
    Example
    VERSION
    "1.0.0"
    URL
    "https://github.com/forexample/example-A/archive/v1.0.0.tar.gz"
    SHA1
    d9b25aeadde5a5b1b60ba2dd39ed1a7a4846589a
)

# Probably more versions for real packages...

# Pick a download scheme
hunter_pick_scheme(
    DEFAULT
    url_sha1_release_debug # For separate release/debug generators, like Makefile
    COMBINED
    url_sha1_combined_release_debug # For Xcode and Visual Studio
)

# Download package.
# Two versions of library will be build:
#     * libexample_A.a
#     * libexample_Ad.a
hunter_download(PACKAGE_NAME Example)
```
Second, specify version in `config.cmake`:
```bash
> grep Example cmake/config.cmake 
hunter_config(Example VERSION 1.0.1)
```
### Using
That's all! Now package can be used:
```bash
> cat CMakeLists.txt
cmake_minimum_required(VERSION 2.8)

include($ENV{HUNTER_ROOT}/cmake/Hunter)
include(hunter_add_package)

hunter_add_package(Example)

find_library(
    example_release
    example_A
    ${EXAMPLE_ROOT}
)

find_library(
    example_debug
    example_A${CMAKE_DEBUG_POSTFIX}
    ${EXAMPLE_ROOT}
)

message("Release: ${example_release}")
message("Debug: ${example_debug}")
> cmake -H. -B_builds
-- [hunter] HUNTER_ROOT: /.../hunter
-- [hunter] EXAMPLE_ROOT: /.../hunter/_base/Install/default (ver.: 1.0.1)
...
[  6%] Creating directories for 'Example-default-release'
[ 12%] Performing download step (download, verify and extract) for 'Example-default-release'
-- downloading...
...
     src='https://github.com/forexample/example-A/archive/v1.0.1.tar.gz'
-- [download 100% complete]
Install the project...
-- Install configuration: "Release"
...
-- Install configuration: "Debug"
...
Release: /.../hunter/_base/Install/default/libexample_A.a
Debug: /.../hunter/_base/Install/default/libexample_Ad.a
```
Note that new cmake variable `EXAMPLE_ROOT` added:
```bash
-- [hunter] EXAMPLE_ROOT: /.../hunter/_base/Install/default (ver.: 1.0.1)
``` 