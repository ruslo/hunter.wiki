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
* Set this variable to `ON` to run auto-install procedure (see module [HunterGate](https://github.com/hunter-packages/gate))
* By default this variable is not set to avoid the starting of unintended package building procedure
* Default: `OFF`
* [Example](https://github.com/ruslo/hunter/wiki/example.hunter.run.install)

### HUNTER_BINARY_DIR (environment variable)
* Use external directory `HUNTER_BINARY_DIR` for building external projects. This variable can be used to fix ["path too long"](https://github.com/ruslo/hunter/wiki/error.external.build.failed#windows) error on windows