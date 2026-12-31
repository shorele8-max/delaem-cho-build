cmake_minimum_required(VERSION 3.22.1)

project(delaem_cho C)

add_library(delaem_cho SHARED main.c)

find_library(log-lib log)

target_link_libraries(delaem_cho ${log-lib})
