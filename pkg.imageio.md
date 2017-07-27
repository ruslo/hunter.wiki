```cmake
find_package(imageio REQUIRED)
target_link_libraries(... imageio::imageio)
```

Same as
```cmake
target_link_libraries(... "-framework ImageIO")
```

* https://developer.apple.com/documentation/imageio?language=objc