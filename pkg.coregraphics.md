```cmake
find_package(coregraphics REQUIRED)
target_link_libraries(... coregraphics::coregraphics)
```

Same as
```cmake
target_link_libraries(... "-framework CoreGraphics")
```

* https://developer.apple.com/documentation/coregraphics?language=objc