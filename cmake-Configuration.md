# cmake Configuration

## cmake options:

| Option                  | Default | Description                                                  |
| ----------------------- | ------- | ------------------------------------------------------------ |
| BGFX_SUPRESS_WARNING    | ON      | BGFX supress warnings.                                       |
| BGFX_BUILD_EXAMPLES     | OFF     | BGFX Build no EXAMPLES                                       |
| USE_PREBUILT_BGFX_TOOLS | ON      | If on, uses the .exe's in {EYOS_SOURCE_DIR}/tools for geometryc and shaderc, otherwise it will be compiled from source |
| BUILD_TESTING           | OFF     | Will build the tests                                         |
| BUILD_WITH_CALNG_FORMAT | OFF     | Build with clang format. Runs clang format                   |
| BUILD_CXX_20            | OFF     | Compiles with C++ 20                                         |
| GIT_SUBMODULE           | ON      | Check submodules during build                                |
| USE_VLD                 | OFF     | Makes use of VLD on windows. Nothing happens on linux        |
| GAINPUT_SAMPLES         | OFF     | Build Samples for Gainput                                    |
| GAINPUT_TESTS           | OFF     | Build Tests for Gainput                                      |
| BUILD_ASSETS            | ON     | Compile meshes and shaders to BGFX binary format              |



## cmake Variables (global)

| Variable                      | Default                                   | Description                                                  |
| ----------------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| CMAKE_INSTALL_PREFIX          | `${CMAKE_CURRENT_SOURCE_DIR}/bin`         |                                                              |
| THIRD_PARTY                   | `${CMAKE_CURRENT_SOURCE_DIR}/third_party` |                                                              |
| ASSETS_DIR                    | `${CMAKE_INSTALL_PREFIX}/data`            |                                                              |
| VS_DEBUGGER_WORKING_DIRECTORY | `${CMAKE_CURRENT_SOURCE_DIR}/build`       | Windows only. *Deprecated* just in case you want to generate a vs studio solution. |



## VLD settings

In case VLD shall be used: `USE_VLD=ON`. VLD needs to be installed on `Program Files(x86)/Visual Leak Detector/include` (*Default installation*) and it needs to be added to the **environment variables**.

The VLD Module (`/cmake/utils/use_vld.cmake`) will set the following global variables in case `USE_VLD=ON`

| Variable         | Default                                                   | Description |
| ---------------- | --------------------------------------------------------- | ----------- |
| VLD_PFILES_X86   | `PROGRAMFILES(X86)")`                                     |             |
| VLD_PFILES       | `PROGRAMFILES`                                            |             |
| VLD_INCLUDE_PATH | `$ENV{${VLD_PFILES_X86}}/Visual Leak Detector/include`    |             |
| VLD_LIB_PATH     | `$ENV{${VLD_PFILES_X86}}/Visual Leak Detector/lib/Win64`  |             |
| VLD_DLL_PATH     | `$ENV{${VLD_PFILES_X86}}/Visual Leak Detector/bin/Win64 ` |             |

The VLD module will copy the content of `VLD_DLL_PATH` to the `RUNTIME_OUTPUT_DIRECTORY` of the given target.

**Example:**

```cmake
# cmake/targets/TargetServer.cmake
# ... code
set_target_properties( EyosDedicatedServer
    PROPERTIES
    ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/build/libs"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/build/libs"
	RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/build/bin"
	VS_DEBUGGER_WORKING_DIRECTORY "${VS_DEBUGGER_WORKING_DIRECTORY}"
)
# ...
if(WIN32)
use_vld(EyosDedicatedServer)
endif(WIN32)
# ...
```

