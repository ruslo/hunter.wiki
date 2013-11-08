* download before first command parsed (need for proper `find_package` command work or external cmake libs)
* internal projects must see each other (forward `<LIB>_ROOT` variable)
* respect environment and cmake `<LIB>_ROOT` variables for customization