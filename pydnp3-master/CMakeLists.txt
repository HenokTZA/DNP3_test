cmake_minimum_required(VERSION 3.18)
project(pydnp3 LANGUAGES CXX)

# Require C++14 or newer (opendnp3 compiles with this fine)
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# --- pybind11 ---
# Prefer a system/installed pybind11 (>= 2.13, needed for Python 3.13)
find_package(pybind11 2.13 CONFIG QUIET)
if(NOT pybind11_FOUND)
  if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/deps/pybind11/CMakeLists.txt")
    message(STATUS "Using vendored pybind11 from deps/pybind11")
    add_subdirectory(deps/pybind11)
    if(DEFINED PYBIND11_VERSION AND PYBIND11_VERSION VERSION_LESS "2.13")
      message(FATAL_ERROR "Vendored pybind11 (${PYBIND11_VERSION}) is too old. Please update to >= 2.13 for Python 3.13.")
    endif()
  else()
    message(FATAL_ERROR "pybind11>=2.13 not found. Install it (pip install pybind11>=2.13) or add it under deps/pybind11.")
  endif()
endif()

# --- opendnp3 (vendored) ---
if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/deps/dnp3/CMakeLists.txt")
  add_subdirectory(deps/dnp3)
else()
  message(FATAL_ERROR "Missing deps/dnp3 submodule. Please initialize submodules (git submodule update --init --recursive).")
endif()

# --- Sources ---
add_library(pydnp3 MODULE
  src/pydnp3.cpp
  src/pydnp3asiopal.cpp
  src/pydnp3asiodnp3.cpp
  src/pydnp3openpal.cpp
  src/pydnp3opendnp3.cpp
)

target_include_directories(pydnp3 PRIVATE
  ${PROJECT_SOURCE_DIR}/deps/dnp3/cpp/libs/include
)

# Link against the opendnp3 libs built from the vendored submodule
target_link_libraries(pydnp3 PRIVATE pybind11::module asiodnp3 asiopal opendnp3 openpal)

# Ensure correct module suffix on each platform
pybind11_extension(pydnp3)
pybind11_strip(pydnp3)
