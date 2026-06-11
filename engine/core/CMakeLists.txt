cmake_minimum_required(VERSION 3.15)
project(duba_core)

add_executable(duba_core src/main.cpp)
target_compile_features(duba_core PRIVATE cxx_std_20)
