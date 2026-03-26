cmake_minimum_required(VERSION 3.5)

project(hello VERSION 1.1)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)
option(USE_CXX_EXCEPTIONS "Enable C++ exception support" ON)

set(CMAKE_CXX_FLAGS "-Wall -Wsign-compare")
set(CMAKE_CXX_FLAGS_DEBUG "-g")
set(CMAKE_CXX_FLAGS_RELEASE "-O3 -D_NDEBUG -DNDEBUG -target wasm64 -nostdlib -Wl,--no-entry -Wl,--export-all")  #[[ comment  ]]

message("FR   : ${CMAKE_CXX_FLAGS_RELEASE}")
message("Build: ${CMAKE_BUILD_TYPE}")

include_directories(.)

# This is to compile the minizinc interface to miniCPP
################################################################################
add_executable(hello src/hello.cpp)


