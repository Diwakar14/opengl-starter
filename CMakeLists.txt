cmake_minimum_required(VERSION 3.20)

project(3dtopics)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(ASSETS_DIR "${CMAKE_SOURCE_DIR}/src/assets")

set(PROGRAM_SOURCE_FILES

src/main.cpp)

include_directories(src)
add_executable(${PROJECT_NAME} ${PROGRAM_SOURCE_FILES})

target_compile_definitions(${PROJECT_NAME} PRIVATE ASSETS_DIR="${CMAKE_SOURCE_DIR}/src/assets")

# install third parties
add_subdirectory(thirdparty/glfw-3.4 "${CMAKE_CURRENT_BINARY_DIR}/glfw_build")
include_directories(thirdparty/glfw-3.4/src)

# installing glew
add_compile_definitions(GLEW_NO_GLU)
set(BUILD_UTILS OFF CACHE BOOL "utilities" FORCE)
add_subdirectory(thirdparty/glew/build/cmake "${CMAKE_CURRENT_BINARY_DIR}/glew_build")
include_directories(thirdparty/glew/include)
set_property(TARGET glew_s PROPERTY FOLDER GLEW)
set_property(TARGET glew PROPERTY FOLDER GLEW)

# install glm
add_subdirectory(thirdparty/glm-1.0.1/glm)
include_directories(thirdparty/glm-1.0.1)

#installing imgui
include_directories(thirdparty/imgui)
include_directories(thirdparty/imgui/backends)

add_library(imgui STATIC
    thirdparty/imgui/imgui.cpp
    thirdparty/imgui/imgui_demo.cpp
    thirdparty/imgui/imgui_draw.cpp
    thirdparty/imgui/imgui_tables.cpp
    thirdparty/imgui/imgui_widgets.cpp
    thirdparty/imgui/backends/imgui_impl_glfw.cpp
    thirdparty/imgui/backends/imgui_impl_opengl3.cpp
)
target_link_libraries(imgui PUBLIC glfw)

include_directories(thirdparty/stb_image)

#install jolt
# set(DOUBLE_PRECISION OFF)
# set(GENERATE_DEBUG_SYMBOLS ON)
# set(OVERRIDE_CXX_FLAGS ON)
# set(CROSS_PLATFORM_DETERMINISTIC OFF)
# set(INTERPROCEDURAL_OPTIMIZATION ON)
# set(FLOATING_POINT_EXCEPTIONS_ENABLED OFF)
# set(CPP_EXCEPTIONS_ENABLED OFF)
# set(CPP_RTTI_ENABLED OFF)
# set(OBJECT_LAYER_BITS 16)
# add_subdirectory(thirdparty/JoltPhysics-5.7.0/Build "${CMAKE_BINARY_DIR}/jolt_build")


target_link_libraries(${PROJECT_NAME} 
    glfw 
    glew_s 
    glm
    imgui
    assimp
    # Jolt
)

add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD 
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    ${ASSETS_DIR}
    ${CMAKE_BINARY_DIR}/assets
)
