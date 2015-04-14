### HUNTER_ENABLED
* TODO
* Default: `ON`

### HUNTER_ROOT
* TODO

### HUNTER_STATUS_PRINT
* Print current build status
* Default: `ON`

### HUNTER_STATUS_DEBUG
* Print a lot of info
* Default: `OFF`

### HUNTER_RUN_INSTALL
* Set this variable to `ON` to run auto-install procedure if it's disabled by `HUNTER_DISABLE_AUTOINSTALL` environment variable
* See `HUNTER_DISABLE_AUTOINSTALL`

### HUNTER_BINARY_DIR (environment variable)
* Use external directory `HUNTER_BINARY_DIR` for building external projects. This variable can be used to fix ["path too long"](https://github.com/ruslo/hunter/wiki/error.external.build.failed#windows) error on windows

### HUNTER_DISABLE_AUTOINSTALL (environment variable)
* Set this environment variable to non-empty value (e.g. `HUNTER_DISABLE_AUTOINSTALL=ON`) to disable automatic initialization of Hunter root directory by HunterGate module. This will give you more control in some advanced usage situations, see [examples](https://github.com/ruslo/hunter/wiki/example.hunter.run.install). Set `HUNTER_RUN_INSTALL=ON` CMake variable each time you want to run auto-install procedure. Note that there is no need to set any variables if Hunter root is already installed.