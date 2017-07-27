```cmake
find_package(glkit REQUIRED)
target_link_libraries(... glkit::glkit)
```

Same as
```cmake
target_link_libraries(... "-framework GLKit")
```

* https://developer.apple.com/documentation/glkit?language=objc