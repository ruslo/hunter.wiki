If your project use external packages (i.e. has command `find_package(Foo)`) you need to patch it first so this packages will be found in Hunter root directory instead of standard one:
```cmake
hunter_add_package(Foo)
find_package(Foo)
```

The reason is that if one package will be found in standard location and other in Hunter they may conflict with each other.

### Example

Consider next example:
```
# Project `Roo` is not awared about Hunter custom locations. It just using regular `find_package`
find_package(ZLIB)
```
```
# Project `Bar` depends on `ZLIB` and `Roo`. Both packages downloaded by `hunter_add_package` commands:
hunter_add_package(Roo)
find_package(Roo)

hunter_add_package(ZLIB)
find_package(ZLIB)
```
![package conflict](https://raw.githubusercontent.com/ruslo/hunter/develop/wiki/package-conflict.png)

### Fix

To fix this issue you need to patch `Roo` so it will use `ZLIB` from Hunter. In terms of CMake code it means adding `HunterGate` and `hunter_add_package` (see [first step](https://github.com/ruslo/hunter#first-step)):
```cmake
include("cmake/HunterGate.cmake")
HunterGate(...)
hunter_add_package(ZLIB)
find_package(ZLIB)
```
![conflict resolved](https://raw.githubusercontent.com/ruslo/hunter/develop/wiki/package-conflict-resolved.png)

Note that SHA1 of Hunter archive in `HunterGate` commands of `Bar` and `Roo` can be different. Same location will be set automatically internally you don't need to manage it manually (see [Multiple HunterGate commands](https://github.com/ruslo/hunter/wiki/usr.multiple.huntergate)).