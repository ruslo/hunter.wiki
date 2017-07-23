##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] Incorrect CMAKE_VS_DEVENV_COMMAND ...`

##### *Explanation*

* [CMAKE_VS_DEVENV_COMMAND](https://cmake.org/cmake/help/v3.0/variable/CMAKE_VS_DEVENV_COMMAND.html) contains full path to `devenv.com` tool. This path used to determine tools which needed to build non-CMake projects (like Boost).

##### *What to do*

* For some reason CMake version that came with Visual Studio doesn't define this variable (see https://github.com/ruslo/hunter/issues/751). As a workaround use standard CMake version from https://cmake.org/download/
* `CMAKE_VS_DEVENV_COMMAND` will be used only if there is no `VS*COMNTOOLS` environment added after Visual Studio installation (this "feature" introduced since Visual Studio 15 2017). You can add such variable manually, e.g. for Visual Studio 15 2017 set environment variable `VS150COMNTOOLS` to value `C:\...\ide\msvc\2017\Common7\Tools`

[1]: https://github.com/ruslo/hunter/wiki/CMake-Variables-%28Developer%29#hunter_ignore_broken_package_error