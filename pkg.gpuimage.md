* [Official](https://github.com/BradLarson/GPUImage)
* [Hunterized](https://github.com/hunter-packages/GPUImage/tree/hunter)

```cmake
hunter_add_package(GPUImage)
find_package(GPUIMage CONFIG)

target_link_libraries(... PUBLIC GPUImage::gpuimage)
```
