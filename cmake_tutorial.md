## Creations:
1. build/
2. src/
3. src/main.cpp
4. CMakeLists.txt

## Editing:

### CMakeLists.txt
cmake_minimum_required(VERSION 3.31)
project(project_name)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED True)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
add_executable(project_name src/main.cpp)

#### Documentation
// Version is bound to change
// Replace project name
// Replace c++ version
// Enable require standard
// To export compile commands to lsp
// Replace project name

### src/main.cpp
// Your main file

## Building:
1. cd build
2. cmake ../
3. cmake --build .
4. ./project_name                               // Replace project name
