## Build Instructions

- Visual studio solutions and project files are used to build on Windows.

### Prerequisites
- Some samples such as PlaybackHW require the [Vulkan SDK](https://vulkan.lunarg.com/).
- Set the required path variable in your system's environment variables:

```
VK_SDK_PATH=<download_location>/VulkanSDK/1.3.204.1
```

### Building

- Open up one of the solution or project files such as `amf/public/samples/CPPSamples_vs2019.sln`.
- Run the build [(MS docs for building/cleaning with Visual Studio)](https://docs.microsoft.com/en-us/visualstudio/ide/building-and-cleaning-projects-and-solutions-in-visual-studio).