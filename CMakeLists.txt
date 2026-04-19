cmake_minimum_required(VERSION 3.10)
project(ClientServer)

set(CMAKE_CXX_STANDARD 11)

find_package(Boost REQUIRED COMPONENTS system)

add_executable(myserver server.cpp)
#add_executable(myclient client.cpp)

target_link_libraries(myserver Boost::system)
#target_link_libraries(myclient Boost::system)
