cmake_minimum_required(VERSION 3.16)
project(NetworkAnalyzer VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# ---- Source files ----
set(SOURCES
    src/main.cpp
    src/common.cpp
    src/network_speed.cpp
    src/ip_checker.cpp
    src/ping.cpp
    src/lan_scanner.cpp
    src/ui.cpp
)

# ---- Headers ----
include_directories(include)

# ---- Executable ----
add_executable(NetworkAnalyzer ${SOURCES})

# ---- Platform-specific settings ----
if(WIN32)
    # Link Windows network libraries
    target_link_libraries(NetworkAnalyzer
        ws2_32
        iphlpapi
    )
    # Subsystem: Console
    if(MSVC)
        set_target_properties(NetworkAnalyzer PROPERTIES
            LINK_FLAGS "/SUBSYSTEM:CONSOLE"
        )
        # MSVC: warning level 4, treat some as errors
        target_compile_options(NetworkAnalyzer PRIVATE /W3 /MP)
        # Suppress POSIX deprecation warnings
        target_compile_definitions(NetworkAnalyzer PRIVATE
            _CRT_SECURE_NO_WARNINGS
            _WINSOCK_DEPRECATED_NO_WARNINGS
        )
    else()
        # MinGW
        target_compile_options(NetworkAnalyzer PRIVATE -Wall -Wextra)
    endif()
else()
    # Linux: link pthread
    find_package(Threads REQUIRED)
    target_link_libraries(NetworkAnalyzer Threads::Threads)

    # Compiler flags
    target_compile_options(NetworkAnalyzer PRIVATE
        -Wall
        -Wextra
        -O2
    )

    # Install target
    install(TARGETS NetworkAnalyzer DESTINATION bin)

    # Capability hint (not automated — user must run manually)
    message(STATUS "Linux: To allow ICMP without root, run after build:")
    message(STATUS "  sudo setcap cap_net_raw+ep ./NetworkAnalyzer")
endif()

# ---- Build type default ----
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

message(STATUS "Building NetworkAnalyzer ${PROJECT_VERSION} [${CMAKE_BUILD_TYPE}]")
message(STATUS "Platform: ${CMAKE_SYSTEM_NAME}")
message(STATUS "Compiler: ${CMAKE_CXX_COMPILER_ID} ${CMAKE_CXX_COMPILER_VERSION}")
