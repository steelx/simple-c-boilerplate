cmake_minimum_required(VERSION 3.21)
project(simple_c_01 VERSION 0.1.0 LANGUAGES C)

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# SDL3 packages
find_package(SDL3 REQUIRED CONFIG)
find_package(SDL3_image CONFIG REQUIRED)
find_package(SDL3_ttf CONFIG REQUIRED)

# third_party
add_library(cjson STATIC ${CMAKE_CURRENT_SOURCE_DIR}/third_party/cjson/cJSON.c)
target_include_directories(
  cjson PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}/third_party/cjson
)

# Header-only third-party libraries
add_library(third_party_headers INTERFACE)
target_include_directories(third_party_headers SYSTEM INTERFACE
  "${CMAKE_CURRENT_SOURCE_DIR}/third_party"
)

add_executable(${PROJECT_NAME}
  src/main.c
  # add additional c files below
)

# Tell the compiler to look inside include/ for header files
target_include_directories(${PROJECT_NAME} PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(${PROJECT_NAME} PRIVATE
  third_party_headers
  SDL3::SDL3 SDL3_image::SDL3_image SDL3_ttf::SDL3_ttf cjson
)


if(CMAKE_C_COMPILER_ID MATCHES "AppleClang|Clang|GNU")
  target_compile_options(
    ${PROJECT_NAME} PRIVATE
    -Wall -Wextra -Wpedantic -Werror -Wshadow -Wstrict-prototypes
  )
endif()

