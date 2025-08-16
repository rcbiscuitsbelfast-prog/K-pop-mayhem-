cmake_minimum_required(VERSION 3.22.1)
project(gunmayhem)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Determine NDK root for native_app_glue
if (DEFINED ANDROID_NDK)
    set(NDK_ROOT ${ANDROID_NDK})
elseif (DEFINED CMAKE_ANDROID_NDK)
    set(NDK_ROOT ${CMAKE_ANDROID_NDK})
elseif (DEFINED ENV{ANDROID_NDK_HOME})
    set(NDK_ROOT $ENV{ANDROID_NDK_HOME})
endif()

if (NOT NDK_ROOT)
    message(FATAL_ERROR "Android NDK path not found")
endif()

add_library(native_app_glue STATIC ${NDK_ROOT}/sources/android/native_app_glue/android_native_app_glue.c)
target_include_directories(native_app_glue PUBLIC ${NDK_ROOT}/sources/android/native_app_glue)

# Paths
set(WORKSPACE_ROOT ${CMAKE_CURRENT_LIST_DIR}/../../../../../)
set(RAYLIB_SRC_DIR ${WORKSPACE_ROOT}/raylib/src)
set(GAME_SRC_DIR ${WORKSPACE_ROOT}/GunMayhem)
set(GAME_CLASSES_DIR ${WORKSPACE_ROOT}/GunMayhem/Classes)
set(GAME_UTILS_DIR ${WORKSPACE_ROOT}/GunMayhem/Utils)

# Raylib static library
add_library(raylib STATIC
    ${RAYLIB_SRC_DIR}/rcore.c
    ${RAYLIB_SRC_DIR}/rmodels.c
    ${RAYLIB_SRC_DIR}/rshapes.c
    ${RAYLIB_SRC_DIR}/rtext.c
    ${RAYLIB_SRC_DIR}/rtextures.c
    ${RAYLIB_SRC_DIR}/utils.c
    ${RAYLIB_SRC_DIR}/raudio.c
)

target_include_directories(raylib PUBLIC ${RAYLIB_SRC_DIR})
target_compile_definitions(raylib PRIVATE PLATFORM_ANDROID GRAPHICS_API_OPENGL_ES2)

# Game sources
file(GLOB GAME_SOURCES
    ${GAME_SRC_DIR}/*.cpp
    ${GAME_CLASSES_DIR}/*.cpp
    ${GAME_UTILS_DIR}/*.cpp
)

add_library(gunmayhem SHARED ${GAME_SOURCES})

target_include_directories(gunmayhem PRIVATE
    ${GAME_SRC_DIR}
    ${GAME_CLASSES_DIR}
    ${GAME_UTILS_DIR}
    ${RAYLIB_SRC_DIR}
)

# Link libraries
find_library(log-lib log)
find_library(android-lib android)
find_library(glesv2-lib GLESv2)
find_library(egl-lib EGL)
find_library(opensles-lib OpenSLES)
find_library(m-lib m)

# Link native libs to raylib first
target_link_libraries(raylib
    PUBLIC
    ${android-lib}
    ${log-lib}
    ${glesv2-lib}
    ${egl-lib}
    ${opensles-lib}
)

# Link everything into the game shared library
# NOTE: NativeActivity will load this library using android.app.lib_name meta-data
#       and raylib (rcore.c) will call main() via android_main()
target_link_libraries(gunmayhem
    raylib
    native_app_glue
    ${log-lib}
    ${android-lib}
    ${glesv2-lib}
    ${egl-lib}
    ${opensles-lib}
    ${m-lib}
)