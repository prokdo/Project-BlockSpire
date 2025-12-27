cmake_minimum_required(VERSION 4.1)
project(Project_BlockSpire LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_program(CLANG_TIDY_EXE NAMES clang-tidy)
if (CLANG_TIDY_EXE)
    set(CMAKE_CXX_CLANG_TIDY ${CLANG_TIDY_EXE}
            --config-file=${CMAKE_SOURCE_DIR}/.clang-tidy
            --quiet
            --warnings-as-errors=*
    )
endif ()

add_executable(Project_BlockSpire
        src/main.cpp
)

target_include_directories(Project_BlockSpire PRIVATE
        ${PROJECT_SOURCE_DIR}/include
)

find_program(CLANG_FORMAT_EXE NAMES clang-format)
if (CLANG_FORMAT_EXE)
    add_custom_target(clang-format
            COMMAND ${CLANG_FORMAT_EXE}
            --dry-run
            --Werror
            --style=file
            ${CMAKE_SOURCE_DIR}/src/*.cpp
            ${CMAKE_SOURCE_DIR}/include/*.hpp
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
    )
endif ()

add_custom_target(clang-tidy
        COMMAND ${CMAKE_COMMAND} --build ${CMAKE_BINARY_DIR} --target Project_BlockSpire
        VERBATIM
)