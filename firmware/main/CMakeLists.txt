# Composition Root: instancia Board, Services, Comms e cria tasks no app_main

set(MAIN_SRCS "")
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/main.cpp")
    list(APPEND MAIN_SRCS "main.cpp")
endif()

idf_component_register(
    SRCS ${MAIN_SRCS}
    INCLUDE_DIRS "."
    REQUIRES board services comms
)
