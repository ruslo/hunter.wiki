### make
* Add `CMAKE_BUILD_TYPE=Release` to default target
* Add extra project with `<LIB>_debug` name
 * add `CMAKE_BUILD_TYPE=Debug` to `CMAKE_ARGS` 
 * skip `DOWNLOAD_COMMAND`
 * set `SOURCE_DIR` to release target source dir
* run top-project `make`

### xcode
* `CMAKE_BUILD_TYPE` will don't have any effect
* No need to add extra project `<LIB>_debug`
* run top-project `xcodebuild -configuration Release` and `xcodebuild -configuration Debug`

### sha1 calc
```bash
> openssl sha1 *.tar.gz
```

### download error
```bash
[ 25%] Performing download step (download, verify and extract) for '...'
-- downloading...
     src='https://github.com/somearchive.tar.gz'
     dst='/.../Download/somearchive.tar.gz'
     timeout='none'
-- [download 100% complete]
-- [download 0% complete]
CMake Error at /.../Stamp/dotest/download-dotest.cmake:9 (file):
  file DOWNLOAD HASH mismatch

    for file: [/.../Download/somearchive.tar.gz]
      expected hash: [48179067d11828dc347f98fc148654f88766529d]
        actual hash: [da39a3ee5e6b4b0d3255bfef95601890afd80709]
```
CMake compiled without system curl library hence download engine not working.
Hash `da39a3ee...` is hash of empty file:
```bash
> touch x
> openssl sha1 x
SHA1(x)= da39a3ee5e6b4b0d3255bfef95601890afd80709
```