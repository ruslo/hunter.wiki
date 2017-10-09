##### *What happens*

* CMake fatal error with one of the messages:
 * `[hunter ** FATAL ERROR **] Configure step failed (dir: ...)`
 * `[hunter ** FATAL ERROR **] Build step failed (dir: ...)`

##### *Explanation*

* Build of some external package failed for some reason

##### *What to do*

* Find a reason of failure. Set [HUNTER_STATUS_DEBUG=ON](https://docs.hunter.sh/en/latest/reference/user-variables.html#hunter-status-debug) to see a lot of info about build

##### *Fixable errors*

###### *Windows*
* "Path too long" error with message:
```
The specified path, file name, or both are too long.  The fully qualified
file name must be less than 260 characters, and the directory name must be
less than 248 characters.
```
can be fixed by setting `HUNTER_ROOT` environment variable to some short path, like `C:\_hunter`. Alternatively you can set `HUNTER_BINARY_DIR` environment variable. In this case all installed packages will be kept in `HUNTER_ROOT` but all builds will be triggered in `HUNTER_BINARY_DIR`. Note that if several Hunter-ID will be send to `HUNTER_BINARY_DIR` they will block each other and will be build sequentially (builds in `HUNTER_ROOT` lock different directories so different Hunter-ID instances work in parallel). Note that the problem is about native build tool (like Visual Studio) and not in CMake. CMake already using [extended-length path `\\?\C:\`](https://msdn.microsoft.com/en-us/library/aa365247.aspx#maxpath) format (see [ConvertToWindowsExtendedPath](https://github.com/Kitware/CMake/blob/cec6e3e9eb9861a3a1a0fd7a3972fa36dd6b9996/Source/kwsys/SystemTools.cxx#L2003)).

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

##### *Reproduce and diagnose package building errors manually*

**WARNING** This may not work always since Hunter can load extra environment variables in internal scripts.

* Once you enabled HUNTER_STATUS_DEBUG, read the error output in order to find how to build the package manually and to reproduce the error. 
Read the output of cmake near the error:

````
[hunter ** FATAL ERROR **] Build step failed (dir: ~/.hunter/_Base/21f5129/d74d0a3/11f31d2/Build/PocoCpp
[hunter ** FATAL ERROR **] [Directory:~/.hunter/_Base/Download/Hunter/0.19.90/21f5129/Unpacked/cmake/projects/PocoCpp]

------------------------------ WIKI -------------------------------
    https://github.com/ruslo/hunter/wiki/error.external.build.failed
-------------------------------------------------------------------

CMake Error at ~/.hunter/_Base/Download/Hunter/0.19.90/21f5129/Unpacked/cmake/modules/hunter_wiki.cmake:12 (message):
Call Stack (most recent call first):
  ~/.hunter/_Base/Download/Hunter/0.19.90/21f5129/Unpacked/cmake/modules/hunter_fatal_error.cmake:20 (hunter_wiki)
  ...
````

Carefuly note the directory that is given near the message "build step failed", and build it, like shown below

````
# this is the directory given by the error message
cd ~/.hunter/_Base/21f5129/d74d0a3/11f31d2/Build/PocoCpp
# the build dir is inside Build/
cd Build
# use make or whatever tool you used as a generator (msvc, xcode, etc)
make 
````
Then, you can diagnose more easily the cause of the error, using you standard build tools.

##### *Unfixable errors*

* File a [bug](https://github.com/ruslo/hunter/issues/new) report please

