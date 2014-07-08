### make
* Add `CMAKE_BUILD_TYPE=Release` to default target
* Add extra project with `<LIB>_debug` name
 * add `CMAKE_BUILD_TYPE=Debug` to `CMAKE_ARGS` 
 * skip `DOWNLOAD_COMMAND`
 * set `SOURCE_DIR` to release target source dir
* run top-project `make`