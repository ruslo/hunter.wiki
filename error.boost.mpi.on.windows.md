##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] MPI is required`

##### *What to do*

* Current boost.mpi version on windows tested with [MS-MPI][1], please install it (`msmpisdk.msi`), check that the command `find_package(MPI REQUIRED)` successfully works then re-run build of cmake project which use hunter

[1]: http://msdn.microsoft.com/en-us/library/bb524831%28v=vs.85%29.aspx