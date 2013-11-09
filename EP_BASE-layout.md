```bash
TMP_DIR      = <base>/tmp/<name>
STAMP_DIR    = <base>/Stamp/<name>
DOWNLOAD_DIR = <base>/Download/<name>
SOURCE_DIR   = <base>/Source/<name>
BINARY_DIR   = <base>/Build/<name>
INSTALL_DIR  = <base>/Install/<name>
```
http://www.cmake.org/cmake/help/v2.8.12/cmake.html#module:ExternalProject

### Tagged layout
```bash
TMP_DIR      = <base>/tmp/<name-tagged[-debug]>
STAMP_DIR    = <base>/Stamp/<name-tagged[-debug]>
DOWNLOAD_DIR = <base>/Download/<name> # use same source for all projects
SOURCE_DIR   = <base>/Source/<name> # use same source for all projects
BINARY_DIR   = <base>/Build/<name-tagged[-debug]>
INSTALL_DIR  = <base>/Install/<tag>
```
Default `tag` value is [default][1]

### Example
* library `foo`
* `CMAKE_DEBUG_POSTFIX` equal `d`
* generator `Unix Makefiles` (`Release` and `Debug` builded separately)
* toolchains: `libcxx` and `libstdcxx`

Result will be:
* create two external projects: `foo`, `food` (`...d` is just debug postfix)
* `TMP_DIR`: `<base>/tmp/foo-libcxx`, `<base>/tmp/foo-libstdcxx`, `<base>/tmp/food-libcxx`, `<base>/tmp/food-libstdcxx`
* `STAMP_DIR`: `<base>/tmp/foo-libcxx`, `<base>/tmp/foo-libstdcxx`, `<base>/tmp/food-libcxx`, `<base>/tmp/food-libstdcxx`
* `DOWNLOAD_DIR`: `<base>/Download/foo`
* `SOURCE_DIR`: `<base>/Source/foo`
* `BINARY_DIR`: `<base>/tmp/foo-libcxx`, `<base>/tmp/foo-libstdcxx`, `<base>/tmp/food-libcxx`, `<base>/tmp/food-libstdcxx`
* `INSTALL_DIR`: `<base>/Install/libcxx`, `<base>/Install/libstdcxx`

When using toolchain libcxx:
* `foo_ROOT` will be setted to `<base>/Install/libcxx`
* `find_package` will return `foo_LIBRARIES` as `debug;<base>/Install/libcxx/foo.a;optimized;<base>/Install/libcxx/food.a`

... using toolchain libstdcxx:
* `foo_ROOT` will be setted to `<base>/Install/libstdcxx`
* `find_package` will return `foo_LIBRARIES` as `debug;<base>/Install/libstdcxx/foo.a;optimized;<base>/Install/libstdcxx/food.a`
[1]: https://github.com/ruslo/polly#defaultcmake
