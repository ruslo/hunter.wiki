After package was installed Hunter will search for the license file in sources. Next priority is used (see [script][1]):
* `LICENSE`
* `LICENSE.txt`
* `COPYING`
* `COPYING.txt`
* `license`
* `license.txt`
* `copying`
* `copying.txt`

If nothing is found the last try is the files found by command `file(GLOB ... "${package_source_dir}/LICENSE*")`.

In case search was successful variable `<PACKAGE>_LICENSE` can be used to obtain full path to the license ([example][2]):

```cmake
hunter_add_package(Boost)
file(READ "${Boost_LICENSE}" boost_license_content)

set(project_license "${CMAKE_CURRENT_BINARY_DIR}/LICENSE.txt")
file(
    WRITE
    "${project_license}"
    "Some info about this project license.\n\n"
    "== 3rd party licenses ==\n\n"
    "== Boost ==\n\n"
    "${boost_license_content}"
)
```


[1]: https://github.com/ruslo/hunter/blob/develop/scripts/try-copy-license.cmake
[2]: https://github.com/ruslo/hunter/blob/develop/examples/Boost/CMakeLists.txt