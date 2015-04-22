##### *What happens*

* CMake fatal error with one of the messages:
 * `[hunter ** FATAL ERROR **] Configure step failed (dir: ...)`
 * `[hunter ** FATAL ERROR **] Build step failed (dir: ...)`

##### *Explanation*

* Build of some external package failed for some reason

##### *What to do*

* Find a reason of failure. Set [HUNTER_STATUS_DEBUG=ON](https://github.com/ruslo/hunter/wiki/CMake-Variables-%28User%29#hunter_status_debug) to see a lot of info about build

##### *Fixable errors*

###### *Windows*
* "Path too long" error with message:
```
The specified path, file name, or both are too long.  The fully qualified
file name must be less than 260 characters, and the directory name must be
less than 248 characters.
```
can be fixed by setting `HUNTER_ROOT` environment variable to some short path, like `C:\_hunter`. Alternatively you can set [HUNTER_BINARY_DIR](https://github.com/ruslo/hunter/wiki/CMake-Variables-%28User%29#hunter_binary_dir-environment-variable) environment variable. In this case all installed packages will be kept in `HUNTER_ROOT` but all builds will be triggered in `HUNTER_BINARY_DIR`. Note that if several Hunter-ID will be send to `HUNTER_BINARY_DIR` they will block each other and will be build sequentially (builds in `HUNTER_ROOT` lock different directories so different Hunter-ID instances work in parallel). Note that the problem is about native build tool (like Visual Studio) and not in CMake. CMake already using [extended-length path `\\?\C:\`](https://msdn.microsoft.com/en-us/library/aa365247.aspx#maxpath) format (see [ConvertToWindowsExtendedPath](https://github.com/Kitware/CMake/blob/cec6e3e9eb9861a3a1a0fd7a3972fa36dd6b9996/Source/kwsys/SystemTools.cxx#L2003)).

###### *Mac OS X*
* Runtime application error:
```
Unknown class * in Interface Builder file at path *.nib
```
Check you have next flags linked to your target:
```cmake
target_link_libraries(... "-all_load" "-ObjC")
```
* [Stackoverflow question](http://stackoverflow.com/questions/1725881)

##### *Unfixable errors*

* File a [bug](https://github.com/ruslo/hunter/issues/new) report please