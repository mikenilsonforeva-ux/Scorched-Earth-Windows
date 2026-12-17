cmake_minimum_required(VERSION 3.20)
project(ScorchedEarth VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(MSVC)
  add_compile_options(/W4 /permissive- /EHsc)
else()
  add_compile_options(-Wall -Wextra)
endif()

option(ENABLE_SANITIZERS "Build with AddressSanitizer and UndefinedBehaviorSanitizer" OFF)
if(ENABLE_SANITIZERS AND CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
  add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address,undefined)
endif()

add_library(scorched_core STATIC
  src/core/weapons.cpp src/core/config.cpp src/core/terrain.cpp src/core/physics.cpp
  src/core/game.cpp src/core/ai.cpp src/core/audio.cpp
  src/render/renderer.cpp src/app/app.cpp)
target_include_directories(scorched_core PUBLIC src)

find_package(SDL2 CONFIG QUIET)
if(NOT TARGET SDL2::SDL2)
  find_package(SDL2 QUIET)
endif()
if(TARGET SDL2::SDL2)
  add_executable(scorched-earth WIN32 src/platform/main_sdl.cpp)
  target_link_libraries(scorched-earth PRIVATE scorched_core SDL2::SDL2)
  if(TARGET SDL2::SDL2main)
    target_link_libraries(scorched-earth PRIVATE SDL2::SDL2main)
  endif()
  target_compile_definitions(scorched-earth PRIVATE SDL_MAIN_HANDLED)
  install(TARGETS scorched-earth RUNTIME DESTINATION .)
else()
  message(WARNING "SDL2 not found: game executable will not be built. Install SDL2 (vcpkg recommended on Windows).")
endif()

install(DIRECTORY assets/ DESTINATION assets)

add_executable(core_test tests/core_test.cpp)
target_link_libraries(core_test PRIVATE scorched_core)
add_executable(ai_probe tests/ai_probe.cpp)
target_link_libraries(ai_probe PRIVATE scorched_core)
add_executable(screens tests/screens.cpp)
target_link_libraries(screens PRIVATE scorched_core)

enable_testing()
add_test(NAME core COMMAND core_test ${CMAKE_SOURCE_DIR}/assets)
add_test(NAME screens COMMAND screens ${CMAKE_SOURCE_DIR}/assets ${CMAKE_CURRENT_BINARY_DIR}/screenshots)
set_tests_properties(core screens PROPERTIES TIMEOUT 120)
