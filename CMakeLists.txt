# check CMAKE version
cmake_minimum_required(VERSION 4.0)

# create project
project(Vol_viewer)

# use C++ 20 (non mandatory for this project)
set(CMAKE_CXX_STANDARD 20)

# add files
set(SRCS
	src/drawablemesh.cpp
	src/main.cpp
	src/volumeImg.cpp
	src/readVTK.cpp
    )
    
set(HEADERS
	src/drawablemesh.h
	src/gui.h
	src/utils.h
	src/volumeBase.h
	src/volumeImg.h
	src/readVTK.h
    )
	

# Add include directories
aux_source_directory("${CMAKE_CURRENT_SOURCE_DIR}/src" PROJECT_SRCS)
# Dependencies folder
set(LIBS_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../libs")
include_directories(SYSTEM "${LIBS_DIR}")

# Add shaders as non-compilable files
file(GLOB_RECURSE SHADER_FILES CONFIGURE_DEPENDS 
     "${CMAKE_CURRENT_SOURCE_DIR}/src/shaders/*")
set_source_files_properties(${SHADER_FILES}
                            PROPERTIES HEADER_FILE_ONLY TRUE)

	
############################### EXTERNAL DEPENDENCIES ################


# OpenGL
find_package(OpenGL REQUIRED)
if(OPENGL_FOUND)
  include_directories(SYSTEM ${OPENGL_INCLUDE_DIR})
endif(OPENGL_FOUND)
# flag for conditional compilation
add_compile_definitions(USE_OPENGL)


# GLEW (download binaries for windows)
set(GLEW_DIR "${LIBS_DIR}/third_party/glew-2.3.1")
include_directories(${GLEW_DIR}/include)
link_directories(${GLEW_DIR}/lib/Release/x64)
# use glew32s only
SET(GLEW_LIBS glew32s.lib)
add_definitions(-DGLEW_STATIC -DGLEW_NO_GLU)


# GLFW (to compile before)
set(GLFW_DIR "${LIBS_DIR}/third_party/glfw-3.5.1")
include_directories(${GLFW_DIR}/include)
link_directories(${GLFW_DIR}/build/src/Release)
SET(GLFW_LIBS glfw3.lib)


# GLM (Header only!)
include_directories(SYSTEM "${LIBS_DIR}/third_party/glm-1.0.3")


# ImGui (just add sources to project)
set(IMGUI_DIR "${LIBS_DIR}/third_party/imgui-1.93.0")
aux_source_directory("${IMGUI_DIR}" PROJECT_SRCS)
# new: add appropriate backends
set(IMGUI_BCK "${IMGUI_DIR}/backends/imgui_impl_glfw.h"
			  "${IMGUI_DIR}/backends/imgui_impl_opengl3.h"
			  "${IMGUI_DIR}/backends/imgui_impl_glfw.cpp"
			  "${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp")					
include_directories(SYSTEM "${IMGUI_DIR}")
include_directories(SYSTEM "${IMGUI_DIR}/backends")

	
################################# BUILD PROJECT ######################
		
# Add executable for project
add_executable(${PROJECT_NAME} ${PROJECT_SRCS} ${SRCS} ${HEADERS} ${IMGUI_BCK})

target_link_libraries(${PROJECT_NAME} ${GLFW_LIBS} ${GLEW_LIBS} ${OPENGL_LIBRARIES})

# Install executable
install(TARGETS ${PROJECT_NAME} DESTINATION bin)

# Add shaders directory
target_sources(${PROJECT_NAME} PRIVATE ${SHADER_FILES})
source_group("Shaders" FILES ${SHADER_FILES})