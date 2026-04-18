cmake_minimum_required(VERSION 3.16)
project(steiner_lab LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if(MSVC)
	add_compile_options(/W4)
else()
	add_compile_options(-Wall -Wextra -Wpedantic)
endif()

add_library(steiner_core
	src/geometry.cpp
	src/boruvka.cpp
	src/euclidean_steiner.cpp
	src/graphviz_export.cpp
	src/input_validator.cpp
	src/input_parser.cpp
	src/file_io.cpp
)
target_include_directories(steiner_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)

add_executable(steiner_lab_app src/main.cpp)
target_link_libraries(steiner_lab_app PRIVATE steiner_core)
