```cmake
find_package(coremedia REQUIRED)
target_link_libraries(... coremedia::coremedia)
```

Same as
```cmake
target_link_libraries(... "-framework CoreMedia")
```

* https://developer.apple.com/documentation/coremedia?language=objc