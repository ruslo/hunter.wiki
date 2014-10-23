##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] Toolchain verification failed`

##### *What to do*

* Analyze both files and fix the error (e.g. remove compiler flags that cause failure). See [rationale][1] for information about flags and predefined macroses
* If it's not the flag but the environment changed (e.g. compiler version update) - [uninstall](https://github.com/ruslo/hunter#uninstall) current hunter base (i.e. `<HUNTER_ROOT>/_Base/<SHA1>/`) so the build can start from scratch. Note that in this case builds with other toolchains will be removed too.
* Remove toolchain info from `HUNTER_ROOT` directory (**not recommended**, may cause all kind of "strange" unexpected errors later)

[1]: https://github.com/ruslo/hunter/wiki/Rationale-%28toolchain-verification%29