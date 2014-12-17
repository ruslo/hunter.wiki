##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] External project reported that build successfull but there are no stamps`

##### *What to do*

* This is some strange build behavior that I've experienced only on windows (Visual Studio and MinGW). Usually after external project build there are some stamps created to mark the successfull installation. But in this case after `cmake --build` command return 0 (i.e. status OK) there are no stamps. The manual run of external build just skip the whole procedures with message `Targets is up to date` which is not true of course
* Try to remove current build directory and re-run cmake build
* Also see [this issue](https://github.com/ruslo/hunter/issues/41#issuecomment-66171382)