```cmake
find_package(foundation REQUIRED)
target_link_libraries(... foundation::foundation)
```

Same as
```cmake
target_link_libraries(... "-framework Foundation")
```

* https://developer.apple.com/documentation/foundation?language=objc