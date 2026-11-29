cmake_minimum_required(VERSION 3.18)
project(mine_me_randomx LANGUAGES C CXX)

include(FetchContent)
set(BUILD_TESTING OFF CACHE BOOL "" FORCE)
set(ARCH "default" CACHE STRING "Portable RandomX architecture" FORCE)
FetchContent_Declare(
  randomx_upstream
  URL https://github.com/tevador/RandomX/archive/refs/tags/v1.2.1.tar.gz
  DOWNLOAD_EXTRACT_TIMESTAMP TRUE
)
FetchContent_GetProperties(randomx_upstream)
if(NOT randomx_upstream_POPULATED)
  FetchContent_Populate(randomx_upstream)
endif()

# Android ARM64 must remain runnable on the Android ARMv8-A baseline.
# RandomX's upstream "default" ARM64 build adds +crypto, which lets the
# compiler emit AES instructions even when the phone does not support them.
# Keep the AArch64 JIT available while compiling all code for the portable
# ARMv8-A baseline. Runtime HWCAP detection decides whether hardware AES is safe.
if(ANDROID AND ANDROID_ABI STREQUAL "arm64-v8a")
  set(RANDOMX_CMAKE_FILE "${randomx_upstream_SOURCE_DIR}/CMakeLists.txt")
  file(READ "${RANDOMX_CMAKE_FILE}" RANDOMX_CMAKE_CONTENT)
  string(FIND
    "${RANDOMX_CMAKE_CONTENT}"
    "add_flag(\"-march=armv8-a+crypto\")"
    RANDOMX_CRYPTO_FLAG_POSITION
  )
  if(RANDOMX_CRYPTO_FLAG_POSITION EQUAL -1)
    message(FATAL_ERROR "RandomX ARM64 crypto compiler flag was not found; refusing a potentially non-portable Android build.")
  endif()
  string(REPLACE
    "add_flag(\"-march=armv8-a+crypto\")"
    "add_flag(\"-march=armv8-a\")"
    RANDOMX_CMAKE_CONTENT
    "${RANDOMX_CMAKE_CONTENT}"
  )
  file(WRITE "${RANDOMX_CMAKE_FILE}" "${RANDOMX_CMAKE_CONTENT}")
endif()

add_subdirectory(${randomx_upstream_SOURCE_DIR} ${randomx_upstream_BINARY_DIR} EXCLUDE_FROM_ALL)

add_library(mine_me_randomx SHARED randomx_bridge.cpp)
target_include_directories(mine_me_randomx PRIVATE ${randomx_upstream_SOURCE_DIR}/src)
target_link_libraries(mine_me_randomx PRIVATE randomx)
set_target_properties(mine_me_randomx PROPERTIES
  CXX_STANDARD 11
  CXX_STANDARD_REQUIRED ON
  POSITION_INDEPENDENT_CODE ON
  OUTPUT_NAME mine_me_randomx
)
