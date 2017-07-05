Platforms: Windows VS9+, Linux, OSX  
Version: currently Ceres 1.12

Ceres Solver is an open source C++ library for modeling and solving large, complicated optimization problems. It can be used to solve Non-linear Least Squares problems with bounds constraints and general unconstrained optimization problems. It is a mature, feature rich, and performant library that has been used in production at Google since 2010. For more, see 

* [Official](http://ceres-solver.org/)
* [Hunterized](https://github.com/hunter-packages/ceres-solver/tree/hunter)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/ceres-solver/CMakeLists.txt)
* Available since [v0.18.30](https://github.com/ruslo/hunter/releases/tag/v0.18.30)
* Maintainer: https://github.com/NeroBurner

##### Usage:
```cmake
hunter_add_package(ceeres-solver)
find_package(Ceres CONFIG REQUIRED)

target_link_libraries(... PRIVATE ceres)
```