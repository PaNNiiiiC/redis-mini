cmake_minimum_required(VERSION 4.2)
project(redis_mini)

set(CMAKE_CXX_STANDARD 20)

add_executable(server server.cpp)
add_executable(client client.cpp)