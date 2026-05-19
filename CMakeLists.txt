cmake_minimum_required(VERSION 3.16)

project(alchemist VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 20)

set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(imgui_SOURCE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/external/imgui)

# Disable shaderc install/tests/examples
set(SHADERC_SKIP_INSTALL ON CACHE BOOL "" FORCE)
set(SHADERC_SKIP_TESTS ON CACHE BOOL "" FORCE)
set(SHADERC_SKIP_EXAMPLES ON CACHE BOOL "" FORCE)

set(ENABLE_OPT OFF CACHE BOOL "" FORCE)
set(ENABLE_HLSL OFF CACHE BOOL "" FORCE)

find_package(Vulkan REQUIRED)

add_subdirectory(external/sdl3)
add_subdirectory(external/glm EXCLUDE_FROM_ALL)
add_subdirectory(external/shaderc)

file(GLOB_RECURSE SOURCES
    src/*.c
    src/*.cpp

    ${imgui_SOURCE_DIR}/imgui.cpp
    ${imgui_SOURCE_DIR}/imgui_demo.cpp
    ${imgui_SOURCE_DIR}/imgui_draw.cpp
    ${imgui_SOURCE_DIR}/imgui_tables.cpp
    ${imgui_SOURCE_DIR}/imgui_widgets.cpp
    ${imgui_SOURCE_DIR}/backends/imgui_impl_sdl3.cpp
    ${imgui_SOURCE_DIR}/backends/imgui_impl_vulkan.cpp
)

add_executable(${PROJECT_NAME} ${SOURCES})

target_include_directories(${PROJECT_NAME} PRIVATE
    ${imgui_SOURCE_DIR}
    ${imgui_SOURCE_DIR}/backends
    ./include
)

target_link_libraries(${PROJECT_NAME} PRIVATE
    Vulkan::Vulkan
    glm
    SDL3::SDL3
    shaderc
)

target_compile_options(${PROJECT_NAME} PRIVATE
    $<$<COMPILE_LANGUAGE:C>: -std=c17 >
)

if (CMAKE_BUILD_TYPE STREQUAL "Release")
    target_compile_options(${PROJECT_NAME} PRIVATE
        $<$<AND:$<OR:$<C_COMPILER_ID:GNU>,$<C_COMPILER_ID:Clang>>,$<COMPILE_LANGUAGE:C>>: -Ofast >
        $<$<AND:$<OR:$<C_COMPILER_ID:GNU>,$<C_COMPILER_ID:Clang>>,$<COMPILE_LANGUAGE:CXX>>: -Ofast >

        $<$<OR:$<C_COMPILER_ID:GNU>,$<C_COMPILER_ID:Clang>>: -ffast-math >
        $<$<C_COMPILER_ID:MSVC>: /fp:fast >
    )
else()
    target_compile_options(${PROJECT_NAME} PRIVATE
        $<$<OR:$<COMPILE_LANGUAGE:C>,$<COMPILE_LANGUAGE:CXX>>: -Wall -Wextra>

        $<$<COMPILE_LANGUAGE:CXX>: -Wpedantic >
    )
endif()

# Add sanitizer for debug build
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    message(STATUS "Enabling AddressSanitizer for Debug build")
    target_compile_options(${PROJECT_NAME} PRIVATE
        $<$<AND:$<C_COMPILER_ID:GNU>,$<COMPILE_LANGUAGE:C>>: -fsanitize=address -fno-omit-frame-pointer >
        $<$<AND:$<C_COMPILER_ID:Clang>,$<COMPILE_LANGUAGE:C>>: -fsanitize=address -fno-omit-frame-pointer >
        $<$<AND:$<C_COMPILER_ID:MSVC>,$<COMPILE_LANGUAGE:C>>: /fsanitize=address >
        
        $<$<AND:$<C_COMPILER_ID:GNU>,$<COMPILE_LANGUAGE:CXX>>: -fsanitize=address -fno-omit-frame-pointer >
        $<$<AND:$<C_COMPILER_ID:Clang>,$<COMPILE_LANGUAGE:CXX>>: -fsanitize=address -fno-omit-frame-pointer >
        $<$<AND:$<C_COMPILER_ID:MSVC>,$<COMPILE_LANGUAGE:CXX>>: /fsanitize=address >
    )
    target_link_options(${PROJECT_NAME} PRIVATE
        $<$<C_COMPILER_ID:GNU>: -fsanitize=address >
        $<$<C_COMPILER_ID:Clang>: -fsanitize=address >
        $<$<C_COMPILER_ID:MSVC>: /fsanitize=address >
        
        $<$<CXX_COMPILER_ID:GNU>: -fsanitize=address >
        $<$<CXX_COMPILER_ID:Clang>: -fsanitize=address >
        $<$<CXX_COMPILER_ID:MSVC>: /fsanitize=address >
    )
endif()

# Pull shaderc dependencies before build
add_custom_command(TARGET ${PROJECT_NAME} PRE_BUILD
    COMMAND python ${CMAKE_CURRENT_SOURCE_DIR}/external/shaderc/utils/git-sync-deps
)

# Copy assets directory to output directory after build
add_custom_target(copy_assets
    COMMAND ${CMAKE_COMMAND} -P ${CMAKE_CURRENT_LIST_DIR}/copy_assets.cmake
)
add_dependencies(${PROJECT_NAME} copy_assets)

# add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
#     COMMAND ${CMAKE_COMMAND} -E copy_directory
#         ${CMAKE_CURRENT_SOURCE_DIR}/assets
#         $<TARGET_FILE_DIR:${PROJECT_NAME}>/assets
# )
