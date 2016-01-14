* [Official](http://www.lua.org/ftp/)
* [Hunterized](https://github.com/hunter-packages/lua)
* [Example](https://github.com/ruslo/hunter/blob/develop/examples/Lua/CMakeLists.txt)
* Available since [v0.12.35](https://github.com/ruslo/hunter/releases/tag/v0.12.35)
* Added by [Denis Kerzhemanov](https://github.com/Dinno) ([pr-283](https://github.com/ruslo/hunter/pull/283))

```cmake
hunter_add_package(Lua)
execute_process(COMMAND "${LUA_ROOT}/bin/lua" ...)
```

