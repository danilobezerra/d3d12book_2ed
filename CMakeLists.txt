cmake_minimum_required(VERSION 3.20)

project("MyD3DProject" LANGUAGES CXX)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build Type" FORCE)
endif()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_compile_definitions(_UNICODE UNICODE)

set(COMMON_DIR   "${CMAKE_CURRENT_SOURCE_DIR}/Common")
set(DEMOS_DIR    "${CMAKE_CURRENT_SOURCE_DIR}/Demos")
set(EXTERNAL_DIR "${CMAKE_CURRENT_SOURCE_DIR}/External")
set(SHADERS_DIR  "${CMAKE_CURRENT_SOURCE_DIR}/Shaders")

# ---------------------------------------------------------------------------
# DirectXTK12
# ---------------------------------------------------------------------------
set(DXTK12_DIR "${EXTERNAL_DIR}/DirectXTK12")

file(GLOB DXTK12_SRCS CONFIGURE_DEPENDS "${DXTK12_DIR}/Src/*.cpp")
add_library(DirectXTK12 STATIC ${DXTK12_SRCS})

target_include_directories(DirectXTK12
    PUBLIC  "${DXTK12_DIR}/Inc"
    PRIVATE "${DXTK12_DIR}/Src"
            "${DXTK12_DIR}/Src/Shaders/Compiled"
)

# ---------------------------------------------------------------------------
# ImGui
# ---------------------------------------------------------------------------
set(IMGUI_DIR "${EXTERNAL_DIR}/imgui")

add_library(imgui STATIC
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/backends/imgui_impl_win32.cpp
    ${IMGUI_DIR}/backends/imgui_impl_dx12.cpp
)

target_include_directories(imgui PUBLIC
    ${IMGUI_DIR}
    ${IMGUI_DIR}/backends
)

target_link_libraries(imgui PRIVATE d3d12 dxgi)

# ---------------------------------------------------------------------------
# DirectXShaderCompiler
# ---------------------------------------------------------------------------
set(DXC_DIR "${EXTERNAL_DIR}/dxc")
set(DXC_IMPORT_LIB "${DXC_DIR}/lib/x64/dxcompiler.lib")
set(DXC_RUNTIME_DLLS
    "${DXC_DIR}/bin/x64/dxcompiler.dll"
    "${DXC_DIR}/bin/x64/dxil.dll"
)

foreach(f IN LISTS DXC_IMPORT_LIB DXC_RUNTIME_DLLS)
    if(NOT EXISTS "${f}")
        message(FATAL_ERROR "DXC incompleto: falta ${f}. Reextraia a release oficial completa.")
    endif()
endforeach()

add_library(dxcompiler SHARED IMPORTED)
set_target_properties(dxcompiler PROPERTIES
    IMPORTED_IMPLIB   "${DXC_IMPORT_LIB}"
    IMPORTED_LOCATION "${DXC_DIR}/bin/x64/dxcompiler.dll"
)
set_property(TARGET dxcompiler APPEND PROPERTY
    INTERFACE_INCLUDE_DIRECTORIES "${DXC_DIR}/inc"
)

# ---------------------------------------------------------------------------
# Common
# ---------------------------------------------------------------------------
set(COMMON_SRCS
    ${COMMON_DIR}/Camera.cpp
    ${COMMON_DIR}/d3dApp.cpp
    ${COMMON_DIR}/d3dUtil.cpp
    ${COMMON_DIR}/DescriptorUtil.cpp
    ${COMMON_DIR}/GameTimer.cpp
    ${COMMON_DIR}/LoadM3d.cpp
    ${COMMON_DIR}/MaterialLib.cpp
    ${COMMON_DIR}/MathHelper.cpp
    ${COMMON_DIR}/MeshGen.cpp
    ${COMMON_DIR}/Prepass.cpp
    ${COMMON_DIR}/PsoLib.cpp
    ${COMMON_DIR}/Random.cpp
    ${COMMON_DIR}/ShaderLib.cpp
    ${COMMON_DIR}/SkinnedData.cpp
    ${COMMON_DIR}/TextureLib.cpp
)

add_library(Common STATIC ${COMMON_SRCS})

target_include_directories(Common
    PUBLIC  "${COMMON_DIR}"
    PRIVATE "${SHADERS_DIR}"
)

target_link_libraries(Common PUBLIC DirectXTK12 dxcompiler d3d12 dxgi)
target_link_libraries(Common PRIVATE imgui)

# ---------------------------------------------------------------------------
# Executable
# ---------------------------------------------------------------------------
add_executable(${PROJECT_NAME}
    src/main.cpp
    ${DEMOS_DIR}/C6_Box/BoxApp.cpp
    ${DEMOS_DIR}/C6_Box/BoxApp.h
)

target_link_libraries(${PROJECT_NAME} PRIVATE Common imgui)

add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        ${DXC_RUNTIME_DLLS}
        $<TARGET_FILE_DIR:${PROJECT_NAME}>
    COMMAND ${CMAKE_COMMAND} -E copy_directory_if_different
        "${SHADERS_DIR}"
        "$<TARGET_FILE_DIR:${PROJECT_NAME}>/Shaders"
    VERBATIM
)