cmake_minimum_required(VERSION 3.10)
#project(stock_monitor VERSION 0.1.0 LANGUAGES C CXX)
project(StockMonitor)

set(CMAKE_CXX_STANDARD 17)

#Find libraries
find_package(CURL REQUIRED)

#executable
add_executable(stock_monitor src/main.cpp)

#Linking
target_link_libraries(stock_monitor CURL::libcurl)

