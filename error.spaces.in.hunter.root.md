##### *What happens*

* CMake fatal error with message:
`[hunter ** FATAL ERROR **] HUNTER_ROOT (...) contains spaces`

##### Explanation

* Though CMake works fine with spaces (hence Hunter) some packages (Makefile-based custom build schemes like Qt or OpenSSL) doesn't work with paths which contain space symbols

##### *What to do*

* Set another `HUNTER_ROOT` [location](https://github.com/ruslo/hunter/wiki/error.detect.hunter.root)