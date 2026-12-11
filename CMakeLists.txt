cmake_minimum_required(VERSION 3.18)
project(tf2_android C CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Check whether the repo uses /src or /mp/src
if(EXISTS "${CMAKE_SOURCE_DIR}/mp/src")
    set(SRC_DIR "${CMAKE_SOURCE_DIR}/mp/src")
else()
    set(SRC_DIR "${CMAKE_SOURCE_DIR}/src")
endif()

add_compile_definitions(
    POSIX
    _POSIX
    LINUX
    _LINUX
    GNUC
    NO_MALLOC_OVERRIDE
    COMPILER_GCC
    TF_DLL
    RAD_TELEMETRY_DISABLED
    NO_STEAM
)

add_compile_options(
    -fpermissive
    -Wno-write-strings
    -Wno-invalid-offsetof
    -Wno-deprecated-declarations
    -fsigned-char
)

include_directories(
    ${SRC_DIR}/common
    ${SRC_DIR}/public
    ${SRC_DIR}/public/tier0
    ${SRC_DIR}/public/tier1
    ${SRC_DIR}/public/vgui
    ${SRC_DIR}/public/vgui_controls
    ${SRC_DIR}/game/shared
    ${SRC_DIR}/game/shared/tf
    ${SRC_DIR}/game/shared/econ
)

# Static support libraries
file(GLOB_RECURSE TIER1_SRC "${SRC_DIR}/tier1/*.cpp")
list(FILTER TIER1_SRC EXCLUDE REGEX ".*(win32|osx|xbox|360).*")
add_library(tier1 STATIC ${TIER1_SRC})

file(GLOB_RECURSE MATHLIB_SRC "${SRC_DIR}/mathlib/*.cpp")
list(FILTER MATHLIB_SRC EXCLUDE REGEX ".*(3dnow|sse|win32|xbox|360).*")
add_library(mathlib STATIC ${MATHLIB_SRC})

file(GLOB_RECURSE VGUI_SRC "${SRC_DIR}/vgui2/vgui_controls/*.cpp")
add_library(vgui_controls STATIC ${VGUI_SRC})

# TF2 Server Library (libserver.so)
file(GLOB_RECURSE SERVER_SRC
    "${SRC_DIR}/game/server/*.cpp"
    "${SRC_DIR}/game/shared/*.cpp"
)
list(FILTER SERVER_SRC EXCLUDE REGEX ".*/(hl2|hl2mp|episodic|cstrike|dod|portal|swarm|win32|xbox|360)/.*")
add_library(server SHARED ${SERVER_SRC})
target_compile_definitions(server PRIVATE GAME_DLL)
target_include_directories(server PRIVATE ${SRC_DIR}/game/server ${SRC_DIR}/game/server/tf)
target_link_libraries(server tier1 mathlib log dl)

# TF2 Client Library (libclient.so)
file(GLOB_RECURSE CLIENT_SRC
    "${SRC_DIR}/game/client/*.cpp"
    "${SRC_DIR}/game/shared/*.cpp"
)
list(FILTER CLIENT_SRC EXCLUDE REGEX ".*/(hl2|hl2mp|episodic|cstrike|dod|portal|swarm|win32|xbox|360)/.*")
add_library(client SHARED ${CLIENT_SRC})
target_compile_definitions(client PRIVATE CLIENT_DLL TF_CLIENT_DLL)
target_include_directories(client PRIVATE ${SRC_DIR}/game/client ${SRC_DIR}/game/client/tf)
target_link_libraries(client tier1 mathlib vgui_controls log dl)
