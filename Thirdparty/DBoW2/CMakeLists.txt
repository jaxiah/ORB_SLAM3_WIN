cmake_minimum_required(VERSION 4.0)
project(DBoW2)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS}  -Wall  -O3 -march=native ")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall  -O3 -march=native")

set(HDRS_DBOW2
  DBoW2/BowVector.h
  DBoW2/FORB.h 
  DBoW2/FClass.h       
  DBoW2/FeatureVector.h
  DBoW2/ScoringObject.h   
  DBoW2/TemplatedVocabulary.h)
set(SRCS_DBOW2
  DBoW2/BowVector.cpp
  DBoW2/FORB.cpp      
  DBoW2/FeatureVector.cpp
  DBoW2/ScoringObject.cpp)

set(HDRS_DUTILS
  DUtils/Random.h
  DUtils/Timestamp.h)
set(SRCS_DUTILS
  DUtils/Random.cpp
  DUtils/Timestamp.cpp)

set(OpenCV_ROOT "D:/_installed/opencv-4.x/x64/vc17/lib")
message("OpenCV_ROOT is " ${OpenCV_ROOT})
find_package(OpenCV REQUIRED)
if(OpenCV_FOUND)
  message("OpenCV found.")
else()
  message(FATAL_ERROR "OpenCV not found.")
endif()

set(Boost_ROOT "D:/_installed/boost_1_89_0/lib/cmake/Boost-1.89.0")
message("Boost_ROOT is " ${Boost_ROOT})
find_package(Boost REQUIRED COMPONENTS serialization)
if(Boost_FOUND)
  message(STATUS "Boost Found: ${Boost_VERSION}")
  message(STATUS "Serialization: ${Boost_SERIALIZATION_LIBRARY}")
  include_directories(${Boost_INCLUDE_DIRS})
else()
  message(FATAL_ERROR "Boost not found.")
endif()

set(LIBRARY_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/lib)

include_directories(${OpenCV_INCLUDE_DIRS})
add_library(DBoW2 STATIC ${SRCS_DBOW2} ${SRCS_DUTILS})
target_link_libraries(DBoW2 ${OpenCV_LIBS} ${Boost_SERIALIZATION_LIBRARY})

