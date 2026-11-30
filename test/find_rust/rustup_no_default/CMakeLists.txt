cmake_minimum_required(VERSION 3.22)
project(RustupNoDefault LANGUAGES CXX)

list(PREPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/../../../cmake")

# Link the installed toolchain under two names in a fresh rustup home with no default.
set(ENV{RUSTUP_HOME} "${CMAKE_CURRENT_BINARY_DIR}/rustup")
unset(ENV{RUSTUP_TOOLCHAIN})
unset(Rust_TOOLCHAIN CACHE)
get_filename_component(rust_bin_dir "${TEST_RUSTC}" DIRECTORY)
get_filename_component(rust_toolchain_dir "${rust_bin_dir}" DIRECTORY)
foreach(toolchain corrosion-test corrosion-test-second)
    execute_process(
        COMMAND "${TEST_RUSTUP}" toolchain link "${toolchain}" "${rust_toolchain_dir}"
        COMMAND_ERROR_IS_FATAL ANY
    )
endforeach()

if(DEFINED TEST_RUST_VERSION)
    find_package(Rust "${TEST_RUST_VERSION}" EXACT REQUIRED)
else()
    find_package(Rust REQUIRED)
endif()
if(NOT Rust_TOOLCHAIN STREQUAL "corrosion-test")
    message(FATAL_ERROR "Expected corrosion-test to be selected, got '${Rust_TOOLCHAIN}'")
endif()
