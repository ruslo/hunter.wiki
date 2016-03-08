* [Official](http://www.avahi.org)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/Avahi/CMakeLists.txt)
* Available since [v0.12.10](https://github.com/ruslo/hunter/releases/tag/v0.12.10)
* Added by [Damien Buhl](https://github.com/daminetreg) ([pr-237](https://github.com/ruslo/hunter/pull/237))

```cmake
hunter_add_package(Avahi)
find_package(Avahi REQUIRED)
target_link_libraries(... Avahi::common Avahi::client Avahi::compat_libdns_sd)
```