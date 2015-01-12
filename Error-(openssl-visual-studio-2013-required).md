##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] OpenSSL: MSVC 2013 minimum required ...`

##### *What to do*

* Install [Visual Studio 2013][1] (my experience: 2012 and 2010(?) is broken)
* If current version of openssl builds fine for you [let me know][2]
* If you have a patch that fix the build [let me know too][2]. Though of course it's better to send it to [openssl](https://github.com/openssl/openssl) directly.

##### *Fixed*

* https://github.com/ruslo/hunter/pull/52

[1]: http://www.visualstudio.com/downloads/download-visual-studio-vs
[2]: https://github.com/ruslo/hunter/issues/new