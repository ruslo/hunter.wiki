```cmake
find_package(corevideo REQUIRED)
target_link_libraries(... corevideo::corevideo)
```

Same as
```cmake
target_link_libraries(... "-framework CoreVideo")
```

* https://developer.apple.com/documentation/corevideo?language=objc