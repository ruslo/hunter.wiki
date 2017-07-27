```cmake
find_package(quartzcore REQUIRED)
target_link_libraries(... quartzcore::quartzcore)
```

Same as
```cmake
target_link_libraries(... "-framework QuartzCore")
```

* https://developer.apple.com/documentation/quartzcore?language=objc