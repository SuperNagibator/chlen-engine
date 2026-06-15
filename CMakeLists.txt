cmake_minimum_required(VERSION 3.15)
project(chlen-engine VERSION 0.1.0)

add_executable(
    ${PROJECT_NAME}
    WIN32
    src/App.cpp
    src/main.cpp
)

target_compile_definitions(${PROJECT_NAME} PUBLIC UNICODE _UNICODE)
