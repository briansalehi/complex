cmake_minimum_required(VERSION 4.0)
project(Complex LANGUAGES CXX)

add_custom_command(
    OUTPUT complex.hpp
    BYPRODUCTS complex.hpp
    COMMAND echo "#pragma once" > complex.hpp
    COMMAND echo "constexpr auto version = \"${CMAKE_VERSION}\";" > complex.hpp
    COMMENT "Generating complex header"
    VERBATIM
)

add_library(complex INTERFACE complex.hpp) 
target_include_directories(complex INTERFACE ${CMAKE_CURRENT_BINARY_DIR})
