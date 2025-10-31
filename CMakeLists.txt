cmake_minimum_required(VERSION 3.20)

project(LIBNETCORE
    VERSION 1.0
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Handle MSVC special flag
if(MSVC)
    add_compile_options(/std:c++latest)
endif()

# Collect source files
file(GLOB_RECURSE LIBNETCORE_SOURCES CONFIGURE_DEPENDS "src/*.cpp")

# Define library target
add_library(NETCORE STATIC ${LIBNETCORE_SOURCES})

# Public include directory (so dependents can include <libnetcore/Server.h>)
target_include_directories(NETCORE
    PUBLIC
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

target_compile_features(NETCORE PUBLIC cxx_std_23)

# Optional: testing support
option(BUILD_TESTS "Build unit tests" OFF)

if(BUILD_TESTS)
    include(FetchContent)
    FetchContent_Declare(
        googletest
        URL https://github.com/google/googletest/archive/refs/tags/v1.17.0.zip
    )

    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)

    enable_testing()

    file(GLOB_RECURSE TEST_SOURCES CONFIGURE_DEPENDS "tests/*.cpp")
    add_executable(NETCORE_tests ${TEST_SOURCES})
    target_link_libraries(NETCORE_tests PRIVATE NETCORE gtest_main)
    add_test(NAME NETCORE_tests COMMAND NETCORE_tests)
endif()
