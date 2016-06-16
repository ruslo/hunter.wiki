# POCO C++ Libraries

* Official Repository: [pocoproject/poco](https://github.com/pocoproject/poco)
* Hunterized Repository: None

```cmake
hunter_add_package(PocoCpp)
find_package(Poco REQUIRED Foundation CONFIG)
target_link_libraries(... Poco::Foundation)
```

`find_package` command requires at least one of the following components, else CMake will fail.

Components are as follows:
- Foundation (Poco::Foundation)
- JSON (Poco::JSON)
- Net (Poco::Net)
- Util (Poco::Util)
- XML (Poco::XML)
- Zip (Poco::Zip)