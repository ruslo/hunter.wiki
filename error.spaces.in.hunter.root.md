##### *What happens*

* CMake fatal error with message:
`[hunter ** FATAL ERROR **] HUNTER_ROOT (...) contains spaces`

##### *Explanation*

* Though CMake works fine with spaces (hence Hunter) some packages doesn't work with paths which contain space symbols. Examples:
 * [OpenSSL](https://github.com/openssl/openssl/pull/185)
 * [Qt (see: `The install path must not contain any spaces`)](http://doc.qt.io/qt-5/windows-building.html)
 * [Boost MINGW](http://article.gmane.org/gmane.comp.lib.boost.devel/259156)

##### *What to do*

* Set another `HUNTER_ROOT` [location](https://github.com/ruslo/hunter/wiki/error.detect.hunter.root) (**recommended**)
* Set `HUNTER_ALLOW_SPACES_IN_PATH=ON` CMake variable to suppress this warning (**not** recommended)