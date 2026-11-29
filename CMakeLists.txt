cmake_minimum_required(VERSION 3.31)
project(fmt-eigenSol VERSION 1.0.1 LANGUAGES CXX)

# add the csCMake system
include(csCMake)

cs_initialize_project(
  NAMESPACE fmt-eigen
  CXX_STANDARD 17
  # no checks: the upstream code as it is (csCMake levels of checks)
  DEFAULT_COMPILE_PROFILES cscmake_checks_none
  # add the default configurations supported by this project, only release
  DEFAULT_CONFIG Release
)

# add libs, executables, etc
add_subdirectory(fmt-eigen)
add_subdirectory(sample)
