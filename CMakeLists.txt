#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
# http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
cmake_minimum_required(VERSION 3.15)
project(libfrancaidl VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/cmake/modules/)
include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
include(CTest)
cmake_policy(SET CMP0054 NEW)

add_compile_options("-D_SILENCE_EXPERIMENTAL_FILESYSTEM_DEPRECATION_WARNING")

find_package(BISON REQUIRED)
find_package(FLEX REQUIRED)
find_package(Threads REQUIRED)

# fmt is a PUBLIC dependency of the installed headers (fmt/core.h).
set(FMT_INSTALL OFF CACHE BOOL "" FORCE)
set(FMT_TEST OFF CACHE BOOL "" FORCE)
add_subdirectory(thirdparty/fmt)
add_library(libfrancaidl_fmt INTERFACE)
target_link_libraries(libfrancaidl_fmt INTERFACE fmt)

add_subdirectory(src/model)
add_subdirectory(src/FDModel)
add_subdirectory(src/validator)
add_subdirectory(src/parser)
add_subdirectory(src/FDParser)

add_library(libfrancaidl INTERFACE)
target_link_libraries(libfrancaidl INTERFACE
    FModel FDModel FValidator IDLParser FDIDLParser)
add_library(libfrancaidl::libfrancaidl ALIAS libfrancaidl)

set(LIBFRANCAIDL_INSTALL_TARGETS
    fmt libfrancaidl_fmt FModel FDModel FValidator IDLParser FDIDLParser libfrancaidl)
install(TARGETS ${LIBFRANCAIDL_INSTALL_TARGETS}
    EXPORT libfrancaidlTargets
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(DIRECTORY thirdparty/fmt/include/fmt DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(EXPORT libfrancaidlTargets
    FILE libfrancaidlTargets.cmake
    NAMESPACE libfrancaidl::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/libfrancaidl)

configure_package_config_file(
    ${PROJECT_SOURCE_DIR}/cmake/libfrancaidlConfig.cmake.in
    ${PROJECT_BINARY_DIR}/libfrancaidlConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/libfrancaidl)
write_basic_package_version_file(
    ${PROJECT_BINARY_DIR}/libfrancaidlConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion)
install(FILES
    ${PROJECT_BINARY_DIR}/libfrancaidlConfig.cmake
    ${PROJECT_BINARY_DIR}/libfrancaidlConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/libfrancaidl)
install(FILES LICENSE NOTICE README.md
    DESTINATION ${CMAKE_INSTALL_DATADIR}/libfrancaidl)

if(BUILD_TESTING)
    find_package(GTest REQUIRED)
    add_subdirectory(test)
endif()
