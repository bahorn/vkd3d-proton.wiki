# Build

* Write shell script for downloading the Aftermath SDK
* Modyfing meson build file to add the new includes



## Code
* Use the VK_NV_device_diagnostics_config extension to initialize and configure
-> https://www.khronos.org/registry/vulkan/specs/1.2-extensions/man/html/VK_NV_device_diagnostics_config.html



Example below is from an MIT Licensed sample project

https://github.com/NVIDIA/nsight-aftermath-samples/blob/master/VkHelloNsightAftermath/VkHelloNsightAftermath.cpp

```

#if defined(USE_NSIGHT_AFTERMATH)
    auto deviceCreateInfoChain = vk::StructureChain<vk::DeviceCreateInfo, vk::DeviceDiagnosticsConfigCreateInfoNV>();
    auto& deviceInfo = deviceCreateInfoChain.get<vk::DeviceCreateInfo>();

    // Initialize Nsight Aftermath for this device.
    //
    // * ENABLE_RESOURCE_TRACKING - this will include additional information about the
    //   resource related to a GPU virtual address seen in case of a crash due to a GPU
    //   page fault. This includes, for example, information about the size of the
    //   resource, its format, and an indication if the resource has been deleted.
    //
    // * ENABLE_AUTOMATIC_CHECKPOINTS - this will enable automatic checkpoints for
    //   all draw calls, compute dispatchs, and resource copy operations that capture
    //   CPU call stacks for those event.
    //
    //   Using this option should be considered carefully. It can cause very high CPU overhead.
    //
    // * ENABLE_SHADER_DEBUG_INFO - this instructs the shader compiler to
    //   generate debug information (line tables) for all shaders. Using this option
    //   should be considered carefully. It may cause considerable shader compilation
    //   overhead and additional overhead for handling the corresponding shader debug
    //   information callbacks.
    //
    vk::DeviceDiagnosticsConfigFlagsNV aftermathFlags =
        vk::DeviceDiagnosticsConfigFlagBitsNV::eEnableResourceTracking |
        vk::DeviceDiagnosticsConfigFlagBitsNV::eEnableAutomaticCheckpoints |
        vk::DeviceDiagnosticsConfigFlagBitsNV::eEnableShaderDebugInfo;
    auto& aftermathInfo = deviceCreateInfoChain.get<vk::DeviceDiagnosticsConfigCreateInfoNV>();
    aftermathInfo.setFlags(aftermathFlags);
#else
    auto deviceInfo = vk::DeviceCreateInfo();
#endif

```

ENABLE_RESOURCE_TRACKING and ENABLED_AUTOMATIC_CHECKPOINTS will be what we want.
ENABLE_SHADER_DEBUG_INFO seems hard to integrate
    
Needs to be somewhere in the init

D3D12CreateDevice calls vkd3d_create_device, can't see any calls to to the functions the above samples call.


grepping for DeviceCreateInfo finds:
vkd3d_create_vk_device in vkd3d/device.c

This function creates the device, so it'll have to go here.



* Instrument areas of interest

Should be safe with just the defaults, so nothing needs to be done.

* Save debug shaders.

Awkward, as it gets directly translated into SPIR-V from DXIL

Will need to other add the ShaderBinary to the database though

* Write the gpu dump code.


* disable on shutdown

d3d12_device_destroy in vkd3d/device.c






In init:
```
GFSDK_Aftermath_EnableGpuCrashDumps setup
-> apiVersion
-> watchedApi
-> gpuCrashDumpCb
---> Callback
---> Needs to be defined
-> shaderDebugInfoCb
---> Callback
---> Doesn't need to be defined
-> descriptionCb
---> callback
---> Doesn't need to be defined
-> pUserData
---> User data for callback
```

```
GFSK_Aftermath_EnableGpuCrashDumps(
    GFSDK_Aftermath_Version_API, // defined in GFSDK_Aftermath_Defines.h
    GFSDK_Aftermath_GpuCrashDumpWatchedApiFlags_Vulkan,
    GFSDK_Aftermath_GpuCrashDumpFeatureFlags_Default, // could enable defer, if wanted.
    crash_callback,
    NULL,
    NULL,
    NULL // Maybe make this include vkd3d version info?
)
```


VK_NV_device_diagnostics_config to configure


In shutdown:
GFSDK_Aftermath_DisableGpuCrashDumps



Make seperate package
do all GFSDK stuff there.
just call two functions from it in device.c to do what we want.


const void* pGpuCrashDump, const uint32_t gpuCrashDumpSize, void* pUserData