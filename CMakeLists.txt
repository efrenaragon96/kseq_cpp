cmake_minimum_required(VERSION 3.14)

set(PROJECT_NAME kseq++)

project(${PROJECT_NAME}
    VERSION 1.0.0
    DESCRIPTION "Modern C++ header-only library for parsing FASTA/FASTQ files"
    LANGUAGES CXX
)

# Header-only interface library
add_library(${PROJECT_NAME} INTERFACE)
add_library(kseq::kseq++ ALIAS ${PROJECT_NAME})

target_include_directories(${PROJECT_NAME} INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

target_compile_features(${PROJECT_NAME} INTERFACE cxx_std_17)

# Install
include(GNUInstallDirs)

install(TARGETS ${PROJECT_NAME}
    EXPORT kseq++Targets
)

install(FILES kseq.hpp
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(EXPORT kseq++Targets
    FILE kseq++Targets.cmake
    NAMESPACE kseq++::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kseq++
)

# Package config
include(CMakePackageConfigHelpers)

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/kseq++Config.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/kseq++Config.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kseq++
)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/kseq++ConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/kseq++Config.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/kseq++ConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kseq++
)
