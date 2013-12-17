* download before first command parsed (need for proper `find_package` command work or external cmake libs)
* internal projects must see each other (forward `<LIB>_ROOT` variable)
* ~~respect environment and cmake `<LIB>_ROOT` variables for customization~~ use `CUSTOM`, all `<LIB>_ROOT` variables will be unset

### about super-project file location
* custom for each user, because each user can have different configurations. If super-project is global, unnecessary rebuilds may occur

### changing version in cmake/config.cmake
* remove `Stamp`, `Build`, `Install`, `tmp` directories of project (like `Stamp/project-default`)
* change `version.cmake`, regenerate cmake project
* Add target `HUNTER_CLEAN_foo` ?