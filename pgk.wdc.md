**WDC**

[Official](https://github.com/CloudPolis/webdav-client-cpp)

[Hunterized](https://github.com/hunter-packages/webdav-client-cpp)

Available since [v1.0.9](https://github.com/CloudPolis/webdav-client-cpp/tree/v1.0.9)

```cmake
hunter_add_package(WDC)
find_package(WDC CONFIG REQUIRED)
target_link_libraries(... WDC::libwdc)
```