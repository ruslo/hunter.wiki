* [Official](https://github.com/fmtlib/fmt)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/fmt/CMakeLists.txt)
* Available since [v0.14.22](https://github.com/ruslo/hunter/releases/tag/v0.14.22)
* Added by [Dmitry Panteleev](https://github.com/dpantele) ([pr-413](https://github.com/ruslo/hunter/pull/413))
* [Testing branch](https://github.com/ingenue/hunter/branches/all?utf8=%E2%9C%93&query=fmt)

```cmake
hunter_add_package(fmt)

find_package(fmt CONFIG REQUIRED)

# or fmt-header-only
target_link_libraries(... fmt) 
```

### Bugs
* Looks like on Android the `<clocale>` API is not implemented, so [`{:n}` formatter ](https://github.com/fmtlib/fmt/issues/305) does not work, see https://github.com/fmtlib/fmt/issues/327