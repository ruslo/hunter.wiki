* [GitHub Official](https://github.com/internaut/ogles_gpgpu)
* [Hunterized](https://github.com/hunter-packages/ogles_gpgpu)
* [Example](https://github.com/ruslo/hunter/blob/master/examples/ogles_gpgpu/foo.cpp)
* Maintainer: https://github.com/ruslo

```cmake
hunter_add_package(ogles_gpgpu)
find_package(ogles_gpgpu CONFIG REQUIRED)
target_link_libraries(... ogles_gpgpu::ogles_gpgpu)
```