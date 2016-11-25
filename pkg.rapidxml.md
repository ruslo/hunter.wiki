* [Official](http://rapidxml.sourceforge.net/)
* [Original Fork of Marcin Kalicinski's RapidXml library](https://github.com/timniederhausen/rapidxml)
* [Hunterized](https://github.com/hunter-packages/rapidxml)
* [Example](https://github.com/ruslo/hunter/tree/master/examples/RapidXML)

```cmake
hunter_add_package(RapidXML)
find_package(RapidXML REQUIRED CONFIG)
target_link_libraries(foo RapidXML::RapidXML)
```