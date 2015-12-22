# CMAKE Variables

### HUNTER_GATE_SHA1
The SHA1 value of the downloaded tar of hunter

### HUNTER_GATE_VERSION
Set to the used version of hunter.

### HUNTER_SELF 
To access the location of downloaded and extracted hunter package. For examples the projects folder can be accessed in the folder 
`${HUNTER_SELF}/cmake/projects`
The Variable is set in module hunter_finalize and computed with HUNTER_GATE_VERSION and HUNTER_GATE_SHA1

