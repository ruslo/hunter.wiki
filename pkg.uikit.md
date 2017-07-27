```cmake
find_package(uikit REQUIRED)
target_link_libraries(... uikit::uikit)
```

Same as
```cmake
target_link_libraries(... "-framework UIKit")
```

* https://developer.apple.com/documentation/uikit?language=objc