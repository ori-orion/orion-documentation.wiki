## These instructions are for Windows Subsystem for Linux 2 (WSL2)-specific fixes for manipulation setup


    1. GPG Installation
    • Error when running “make” command
![image](https://user-images.githubusercontent.com/1990954/167301623-f7ef85aa-b729-4084-b14a-0c70ecf21d57.png)

Reason: -lboost_thread not included in CMakeLists.txt
Solution: use “CMakeLists for GPG error.txt” to replace the original CMakeLists.txt. Remember to rename the file.
    • Run the “sudo make install” command (although it’s said to be optional)

    2. Caffe Installation
    • Clone the Caffe folder from Github. Compile according to the Compile section in  https://caffe.berkeleyvision.org/installation.html (for CPU-only Caffe and “make distribute”) 
    • Error when running “make all” command
![image](https://user-images.githubusercontent.com/1990954/167301628-f30a51fd-a539-4ddc-b930-655608a29ddb.png)

Reason: opencv2 folder is inside a directory named opencv4
Solution: sudo cp -r /usr/include/opencv4/opencv2 /usr/include/opencv2. Run the command to copy the directory so that Caffe can find it.
    • Error: error: ‘CV_LOAD_IMAGE_COLOR’ was not declared in this scope or error: ‘CV_LOAD_IMAGE_COLOR’ was not declared in this scope
Reason: certain functions were changed from OpenCV version 2 to 4
Solution: Follow the instructions in the link below:
https://github.com/BVLC/caffe/issues/6680#issuecomment-622989343
    • Error: make: .build_release/tools/caffe: Command not found
Solution: After this error in “make runtest”, rerun “make all” and “make test”
    • After debugging, remember to use “make clean” before rerunning “make” and “make test”
    • Error:
![image](https://user-images.githubusercontent.com/1990954/167301634-89524472-16ad-415f-bcad-c4636465714e.png)

Potential reason: the Python2 path in Makefile.config (line 77) isn’t correct
Solution: change the path in Makefile.config
    • Building Caffe with Python3 setting
Uncomment line 81-83 in Makefile.config




    • Error:
![image](https://user-images.githubusercontent.com/1990954/167301639-daeac864-a4f7-4118-8601-e3b87be5aeb0.png)

Potential solution: https://github.com/BVLC/caffe/issues/4843

    3. GPD Installation
    • For GPD downloaded from Github, rename the directory from gpd-master to gpd. This is the reason why some gpd files can’t be find during compilation
    • In FindCaffe.cmake, set the path for Caffe to the ones to the “distribute” directory in your Caffe directory. Follow the example below:
![image](https://user-images.githubusercontent.com/1990954/167301644-3d0624eb-4a59-4a17-bbf9-ff4b7eee0642.png)

    • Error: CMake Error: The following variables are used in this project, but they are set to NOTFOUND. for GENERATOR_LIB and GENERATOR_LIB_INCLUDE_DIR
Reason: GPD fails to find GPD
Solution: Run the “sudo make install” command in the GPG directory

CMakeLists for GPG error:
```
cmake_minimum_required(VERSION 2.8)
project(gpg)
set(CMAKE_BUILD_TYPE Release)

# Boost
find_package(Boost REQUIRED)
find_package(Boost 1.36.0 COMPONENTS system filesystem thread date_time iostreams serialization chrono atomic regex)
include_directories(${Boost_INCLUDE_DIRS})

# Eigen library
include_directories(${EIGEN3_INCLUDE_DIR})

# PCL
find_package(PCL REQUIRED)
include_directories(${PCL_INCLUDE_DIRS})
link_directories(${PCL_LIBRARY_DIRS})
add_definitions(${PCL_DEFINITIONS})

## Set compiler optimization flags
set(CMAKE_CXX_FLAGS "-O3 -fopenmp -fPIC -Wno-deprecated -Wenum-compare")
# set(CMAKE_CXX_FLAGS "-O3 -fopenmp -march=native -mfpmath=sse -funroll-loops -fPIC -Wno-deprecated -Wenum-compare") # no improvement
# set(CMAKE_CXX_FLAGS "-frename-registers -Ofast -march=native -fopenmp -fPIC -Wno-deprecated -Wenum-compare") # no improvement
 
# Add the headers from the <include> directory
include_directories(include)
 
# Generate the shared library from the sources
add_library(${PROJECT_NAME}_grasp_candidates_generator SHARED src/${PROJECT_NAME}/candidates_generator.cpp)

# Other libraries
add_library(${PROJECT_NAME}_antipodal src/${PROJECT_NAME}/antipodal.cpp)
add_library(${PROJECT_NAME}_cloud_camera src/${PROJECT_NAME}/cloud_camera.cpp)
add_library(${PROJECT_NAME}_config_file src/${PROJECT_NAME}/config_file.cpp)
add_library(${PROJECT_NAME}_eigen_utils src/${PROJECT_NAME}/eigen_utils.cpp)
add_library(${PROJECT_NAME}_finger_hand src/${PROJECT_NAME}/finger_hand.cpp)
add_library(${PROJECT_NAME}_frame_estimator src/${PROJECT_NAME}/frame_estimator.cpp)
add_library(${PROJECT_NAME}_grasp src/${PROJECT_NAME}/grasp.cpp)
add_library(${PROJECT_NAME}_grasp_set src/${PROJECT_NAME}/grasp_set.cpp)
add_library(${PROJECT_NAME}_hand_search src/${PROJECT_NAME}/hand_search.cpp)
add_library(${PROJECT_NAME}_local_frame src/${PROJECT_NAME}/local_frame.cpp)
add_library(${PROJECT_NAME}_plot src/${PROJECT_NAME}/plot.cpp)
add_library(${PROJECT_NAME}_point_list src/${PROJECT_NAME}/point_list.cpp)

# This executable is for testing the shared library
add_executable(${PROJECT_NAME}_generate_candidates src/generate_candidates.cpp)
target_link_libraries(${PROJECT_NAME}_generate_candidates 
                      ${PROJECT_NAME}_config_file 
                      ${PROJECT_NAME}_grasp_candidates_generator)

# Linking for libraries
target_link_libraries(${PROJECT_NAME}_antipodal 
                      ${PROJECT_NAME}_point_list)

target_link_libraries(${PROJECT_NAME}_cloud_camera 
                      ${PROJECT_NAME}_eigen_utils 
                      ${PCL_LIBRARIES})

target_link_libraries(${PROJECT_NAME}_eigen_utils 
                      ${EIGEN_LIBRARIES})

target_link_libraries(${PROJECT_NAME}_frame_estimator 
                      ${PROJECT_NAME}_cloud_camera 
                      ${PROJECT_NAME}_local_frame)

target_link_libraries(${PROJECT_NAME}_grasp 
                      ${PROJECT_NAME}_finger_hand)

target_link_libraries(${PROJECT_NAME}_grasp_set 
                      ${PROJECT_NAME}_antipodal 
                      ${PROJECT_NAME}_grasp 
                      ${PROJECT_NAME}_local_frame 
                      ${PROJECT_NAME}_point_list)

target_link_libraries(${PROJECT_NAME}_hand_search 
                      ${PROJECT_NAME}_antipodal 
                      ${PROJECT_NAME}_cloud_camera  
                      ${PROJECT_NAME}_frame_estimator 
                      ${PROJECT_NAME}_grasp_set 
                      ${PROJECT_NAME}_plot)

target_link_libraries(${PROJECT_NAME}_local_frame 
                      ${PCL_LIBRARIES})

target_link_libraries(${PROJECT_NAME}_grasp_candidates_generator
                      ${Boost_LIBRARIES})

target_link_libraries(${PROJECT_NAME}_generate_candidates
                      ${Boost_LIBRARIES})

target_link_libraries(${PROJECT_NAME}_plot 
                      ${PROJECT_NAME}_cloud_camera 
                      ${PROJECT_NAME}_grasp_set 
                      ${PROJECT_NAME}_local_frame)

target_link_libraries(${PROJECT_NAME}_grasp_candidates_generator 
                      ${PROJECT_NAME}_hand_search)
                      
target_link_libraries(${PROJECT_NAME}_point_list 
                      ${PROJECT_NAME}_eigen_utils)

target_link_libraries(${PROJECT_NAME}_grasp_candidates_generator
                      "-lboost_thread")

target_link_libraries(${PROJECT_NAME}_generate_candidates
                      "-lboost_thread")

# Rename executable.
set_target_properties(${PROJECT_NAME}_generate_candidates 
                      PROPERTIES OUTPUT_NAME generate_candidates 
                      PREFIX "")

set_target_properties(${PROJECT_NAME}_grasp_candidates_generator 
                      PROPERTIES OUTPUT_NAME grasp_candidates_generator)

# Set the location for library installation (/usr/lib in this case is not really necessary)
# Use "sudo make install" to apply
install(TARGETS ${PROJECT_NAME}_grasp_candidates_generator 
        DESTINATION lib)

install(DIRECTORY include/gpg DESTINATION include)
```