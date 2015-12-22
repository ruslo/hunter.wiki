# Global Variables

### HUNTER_GATE_SHA1
The SHA1 value of the downloaded tar of hunter

### HUNTER_GATE_VERSION
Set to the used version of hunter.

### HUNTER_SELF 
To access the location of downloaded and extracted hunter package. For examples the projects folder can be accessed in the folder 
`${HUNTER_SELF}/cmake/projects`
The Variable is set in module hunter_finalize and computed with HUNTER_GATE_VERSION and HUNTER_GATE_SHA1

### HUNTER_INSTALL_PREFIX
The default install location

# Package Specific
Package specific variables are available in configuring schemes in the form of @variable_name@

### HUNTER_PACKAGE_NAME
Set to the package being installed without the version or component. For example while installing component 'test' of Boost, HUNTER_PACKAGE_NAME will be set to 'Boost'.

