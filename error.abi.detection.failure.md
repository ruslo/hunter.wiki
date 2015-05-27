##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] ABI not detected for C compiler`

##### *Explanation*

CMake failed to detect compiler ABI info:
```
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - failed
```

This indicates some compiler problems and may lead to incorrect builds, see [issue #121](https://github.com/ruslo/hunter/issues/121). Also such error occurs when your compiler is [forced](http://www.cmake.org/cmake/help/v3.2/module/CMakeForceCompiler.html).

##### *What to do*

* You need to fix your toolchain