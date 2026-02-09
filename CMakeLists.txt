cmake_minimum_required(VERSION 3.14)
project(kseq_cpp
    VERSION 1.0.0
    DESCRIPTION "Modern C++ header-only library for parsing FASTA/FASTQ files"
    LANGUAGES CXX
)

# Header-only interface library
add_library(kseq_cpp INTERFACE)
add_library(kseq_cpp::kseq_cpp ALIAS kseq_cpp)

target_include_directories(kseq_cpp INTERFACE
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:include>
)

target_compile_features(kseq_cpp INTERFACE cxx_std_17)

# Install
include(GNUInstallDirs)

install(TARGETS kseq_cpp
    EXPORT kseq_cppTargets
)

install(FILES kseq.hpp
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

install(EXPORT kseq_cppTargets
    FILE kseq_cppTargets.cmake
    NAMESPACE kseq_cpp::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kseq_cpp
)

# Package config
include(CMakePackageConfigHelpers)

configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/cmake/kseq_cppConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/kseq_cppConfig.cmake
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kseq_cpp
)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/kseq_cppConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/kseq_cppConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/kseq_cppConfigVersion.cmake
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/kseq_cpp
)
