cmake_minimum_required(VERSION 3.10)
project(__name__)

set(W32_DIR "${CMAKE_CURRENT_LIST_DIR}/W32")
file(GLOB APP_CPP ${CMAKE_CURRENT_LIST_DIR}/*.cpp)

add_executable(${PROJECT_NAME} WIN32 ${APP_CPP} __name__.rc)

target_include_directories(${PROJECT_NAME} PRIVATE ${W32_DIR})

target_compile_definitions(${PROJECT_NAME} PRIVATE WIN32 _WINDOWS _UNICODE UNICODE)