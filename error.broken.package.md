##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] Broken package ...`

##### *What to do*

* Seems that the package is broken for current configuration (version, toolchain, option, ...)
* Set [HUNTER_IGNORE_BROKEN_PACKAGE_ERROR][1] to ignore message and try to build package anyway

[1]: https://github.com/ruslo/hunter/wiki/CMake-Variables-%28Developer%29#hunter_ignore_broken_package_error