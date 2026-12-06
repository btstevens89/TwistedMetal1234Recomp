cmake_minimum_required(VERSION 3.20)
project(TwistedMetal1234Recomp LANGUAGES C CXX)

# Each game is a separate executable: the recompiled game code is linked into
# it, and the framework's build expects one game per CMake project. This
# top-level project builds every game under games/ into <build>/<id>/ and, on
# Windows, builds the hub menu that starts them into <build>/.
include(ExternalProject)

if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING
        "Build type (Release, RelWithDebInfo, Debug, MinSizeRel)" FORCE)
endif()
if(NOT CMAKE_CONFIGURATION_TYPES)
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS
        Release RelWithDebInfo Debug MinSizeRel)
endif()

option(TM_ALLOW_DEBUG_BUILD
    "Allow unoptimized Debug (-O0) game subbuilds (very slow compile and runtime)"
    OFF)

set(_tm_sub_build_type "${CMAKE_BUILD_TYPE}")
if(CMAKE_BUILD_TYPE STREQUAL "Debug" AND NOT TM_ALLOW_DEBUG_BUILD)
    message(WARNING
        "CMAKE_BUILD_TYPE=Debug compiles the huge generated game C at -O0, "
        "which is extremely slow to build and run. Passing RelWithDebInfo to "
        "game subbuilds instead (optimized + debug symbols + PSX_DEBUG_TOOLS). "
        "Set -DTM_ALLOW_DEBUG_BUILD=ON to force -O0.")
    set(_tm_sub_build_type "RelWithDebInfo")
endif()

set(TM_GAMES tm1 tm2 tm3 tm4 CACHE STRING "Games to include in the top-level build")
set(TM_TITLE_tm1 "Twisted Metal")
set(TM_TITLE_tm2 "Twisted Metal 2")
set(TM_TITLE_tm3 "Twisted Metal III")
set(TM_TITLE_tm4 "Twisted Metal 4")
set(TM_SUB_tm1 "1995  -  SingleTrac")
set(TM_SUB_tm2 "1996  -  SingleTrac")
set(TM_SUB_tm3 "1998  -  989 Studios")
set(TM_SUB_tm4 "1999  -  989 Studios")
# Box art names in the libretro-thumbnails project; the hub downloads them.
set(TM_COVER_tm1 "Twisted Metal (USA)")
set(TM_COVER_tm2 "Twisted Metal 2 (USA)")
set(TM_COVER_tm3 "Twisted Metal III (USA)")
set(TM_COVER_tm4 "Twisted Metal 4 (USA)")
set(TM_EXE_tm1 "TwistedMetal_Recompiled")
set(TM_EXE_tm2 "TwistedMetal2_Recompiled")
set(TM_EXE_tm3 "TwistedMetal3_Recompiled")
set(TM_EXE_tm4 "TwistedMetal4_Recompiled")

set(_tm_sub_cmake_args
    "-DCMAKE_BUILD_TYPE=${_tm_sub_build_type}"
)
if(CMAKE_C_COMPILER)
    list(APPEND _tm_sub_cmake_args "-DCMAKE_C_COMPILER=${CMAKE_C_COMPILER}")
endif()
if(CMAKE_CXX_COMPILER)
    list(APPEND _tm_sub_cmake_args "-DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}")
elseif(CMAKE_C_COMPILER MATCHES "clang(\\.exe)?$")
    string(REGEX REPLACE "clang(\\.exe)?$" "clang++\\1" _tm_cxx "${CMAKE_C_COMPILER}")
    list(APPEND _tm_sub_cmake_args "-DCMAKE_CXX_COMPILER=${_tm_cxx}")
endif()
if(CMAKE_MAKE_PROGRAM)
    list(APPEND _tm_sub_cmake_args "-DCMAKE_MAKE_PROGRAM=${CMAKE_MAKE_PROGRAM}")
endif()
if(CMAKE_TOOLCHAIN_FILE)
    list(APPEND _tm_sub_cmake_args "-DCMAKE_TOOLCHAIN_FILE=${CMAKE_TOOLCHAIN_FILE}")
endif()
foreach(_tm_fwd_var IN ITEMS
        CMAKE_C_COMPILER_LAUNCHER
        CMAKE_CXX_COMPILER_LAUNCHER
        PSXRECOMP_ROOT
        RECOMP_UI_ROOT
        PSX_SDL_BACKEND
        PSX_SDL3_FETCH
        PSX_DEPS_OFFLINE
        PSX_ENABLE_VULKAN
        PSX_DEBUG_TOOLS
        PSX_RECOMP_UI
        PSX_NETPLAY
        PSX_PGXP_VARIANT
        PSXRECOMP_REQUIRE_GAME_C
        SDL3_DIR)
    if(DEFINED ${_tm_fwd_var} AND NOT "${${_tm_fwd_var}}" STREQUAL "")
        list(APPEND _tm_sub_cmake_args "-D${_tm_fwd_var}=${${_tm_fwd_var}}")
    endif()
endforeach()

# The recompiled C for a game is generated from your own disc and is not part of
# the repository. A game without it is left out, so you can build only the
# games you own.
set(_tm_games_txt "# Title|Subtitle|executable relative to this file|cover name\n")
set(_tm_built)
foreach(g IN LISTS TM_GAMES)
    file(GLOB _tm_generated "${CMAKE_CURRENT_SOURCE_DIR}/games/${g}/generated/*.c")
    if(NOT _tm_generated)
        message(WARNING "${TM_TITLE_${g}}: no recompiled code in games/${g}/generated. "
                        "Run tools/generate.sh ${g} <your disc image> to include it.")
        continue()
    endif()
    list(APPEND _tm_built ${g})
    ExternalProject_Add(${g}
        SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/games/${g}"
        BINARY_DIR "${CMAKE_BINARY_DIR}/${g}"
        CMAKE_ARGS ${_tm_sub_cmake_args}
        BUILD_COMMAND "${CMAKE_COMMAND}" --build <BINARY_DIR> --target psx-runtime
        INSTALL_COMMAND ""
        BUILD_ALWAYS ON
        USES_TERMINAL_CONFIGURE ON
        USES_TERMINAL_BUILD ON)
    string(APPEND _tm_games_txt
        "${TM_TITLE_${g}}|${TM_SUB_${g}}|${g}/${TM_EXE_${g}}${CMAKE_EXECUTABLE_SUFFIX}|${TM_COVER_${g}}\n")
endforeach()
if(NOT _tm_built)
    message(FATAL_ERROR "No game has recompiled code yet. Generate at least one first:\n"
                        "  tools/setup_framework.sh\n"
                        "  tools/generate.sh tm1 \"/path/to/Twisted Metal.chd\"")
endif()
file(WRITE "${CMAKE_BINARY_DIR}/games.txt" "${_tm_games_txt}")

# Default display settings for a fresh build; a player's own file is left alone.
if(NOT EXISTS "${CMAKE_BINARY_DIR}/shared-settings.toml")
    configure_file("${CMAKE_CURRENT_SOURCE_DIR}/hub/default-settings.toml"
                   "${CMAKE_BINARY_DIR}/shared-settings.toml" COPYONLY)
endif()

if(WIN32)
    # No icon is built in: the hub downloads it on its first start (hub.c,
    # fetch_icon); it is not ours to redistribute.
    set(_tm_hub_sources hub/hub.c)
    add_executable(TwistedMetal1234Recomp WIN32 ${_tm_hub_sources})
    target_compile_definitions(TwistedMetal1234Recomp PRIVATE UNICODE _UNICODE)
    target_link_options(TwistedMetal1234Recomp PRIVATE -municode -static)
    target_link_libraries(TwistedMetal1234Recomp PRIVATE gdiplus msimg32 urlmon)
    # Cover images are not committed: the hub downloads missing ones itself. Any
    # already in hub/covers (tools/fetch_covers.sh) are copied beside it.
    file(GLOB _tm_covers "${CMAKE_CURRENT_SOURCE_DIR}/hub/covers/*.png")
    foreach(_tm_cover IN LISTS _tm_covers)
        get_filename_component(_tm_cover_name "${_tm_cover}" NAME)
        configure_file("${_tm_cover}" "${CMAKE_BINARY_DIR}/covers/${_tm_cover_name}" COPYONLY)
    endforeach()
else()
    message(STATUS "The hub menu (hub/hub.c) is Windows-only; start each built game from its own directory:")
    foreach(g IN LISTS _tm_built)
        message(STATUS "  ${g}: ${CMAKE_BINARY_DIR}/${g}/${TM_EXE_${g}}${CMAKE_EXECUTABLE_SUFFIX}")
    endforeach()
endif()
