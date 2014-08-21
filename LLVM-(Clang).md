##### LLVM (Clang)

* [Official](http://llvm.org/releases/download.html)

```cmake
hunter_add_package(LLVM)
message("Clang++: ${LLVM_ROOT}/bin/clang++")
```