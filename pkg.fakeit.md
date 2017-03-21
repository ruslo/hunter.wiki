##### FakeIt

* [Official](https://github.com/eranpeer/FakeIt)
* [Hunterized](https://github.com/hunter-packages/FakeIt)
* Available since [v0.18.24](https://github.com/ruslo/hunter/releases/tag/v0.18.24)

```cmake
hunter_add_package(FakeIt)
find_package(FakeIt CONFIG REQUIRED)
target_link_libraries(... FakeIt::FakeIt)
```