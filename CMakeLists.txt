cmake_minimum_required(VERSION 3.15)
project(SegmentTreeGame)

set(CMAKE_CXX_STANDARD 17)

# Copy data files to build directory
file(COPY data/ DESTINATION ${CMAKE_BINARY_DIR}/data)

add_executable(SegmentTreeGame
    SegmentTree.cpp
    BuildOperations.cpp
    QueryOperations.cpp
    UpdateOperations.cpp
    main.cpp
)

target_include_directories(SegmentTreeGame PRIVATE .)
