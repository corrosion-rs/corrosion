corrosion_tests_add_test(find_rust "")
corrosion_tests_add_test(rustup_proxy "")

find_program(rustup rustup)
if(NOT rustup)
    set_tests_properties(rustup_proxy_build rustup_proxy_cleanup PROPERTIES DISABLED 1)
endif()

if(rustup AND Rust_TOOLCHAIN_IS_RUSTUP_MANAGED)
    set(rustup_test_cache_vars
        "TEST_RUSTC:FILEPATH=${Rust_COMPILER}"
        "TEST_RUSTUP:FILEPATH=${rustup}"
    )
    corrosion_tests_add_test(rustup_no_default "" CACHE_VARS ${rustup_test_cache_vars})
    corrosion_tests_add_test(rustup_no_default_exact "" TEST_SRC_DIR rustup_no_default CACHE_VARS
        ${rustup_test_cache_vars}
        "TEST_RUST_VERSION:STRING=${Rust_VERSION_MAJOR}.${Rust_VERSION_MINOR}"
    )
endif()
