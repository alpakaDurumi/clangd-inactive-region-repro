cmake_minimum_required(VERSION 3.20)
project(clangd-inactive-region-repro CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_library(used STATIC used.cpp)
target_precompile_headers(used PRIVATE pch.h)
target_include_directories(used PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/deps/target-lib"
  "${CMAKE_CURRENT_SOURCE_DIR}")

add_library(bystander STATIC deps/bystander-lib/bystander.cpp)
target_precompile_headers(bystander PRIVATE pch.h)
target_include_directories(bystander PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/shadow"
  "${CMAKE_CURRENT_SOURCE_DIR}")
