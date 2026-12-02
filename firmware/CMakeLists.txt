cmake_minimum_required(VERSION 3.16)

# Expõe ../protocol como componente ESP-IDF antes de incluir project.cmake
set(EXTRA_COMPONENT_DIRS "${CMAKE_CURRENT_LIST_DIR}/../protocol")

# Injeta metadados de versão e Git automaticamente
set(FW_VERSION "0.1.0" CACHE STRING "Versão do firmware")

execute_process(
    COMMAND git rev-parse --short HEAD
    WORKING_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}"
    OUTPUT_VARIABLE GIT_HASH
    OUTPUT_STRIP_TRAILING_WHITESPACE
    ERROR_QUIET
)
if(NOT GIT_HASH)
    set(GIT_HASH "unknown")
endif()

execute_process(
    COMMAND git status --porcelain
    WORKING_DIRECTORY "${CMAKE_CURRENT_LIST_DIR}"
    OUTPUT_VARIABLE GIT_STATUS_OUTPUT
    OUTPUT_STRIP_TRAILING_WHITESPACE
    ERROR_QUIET
)
if(GIT_STATUS_OUTPUT)
    set(GIT_DIRTY 1)
else()
    set(GIT_DIRTY 0)
endif()

add_compile_definitions(
    FW_VERSION="${FW_VERSION}"
    GIT_HASH="${GIT_HASH}"
    GIT_DIRTY=${GIT_DIRTY}
)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(ssl_robot)
