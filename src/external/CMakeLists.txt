cmake_minimum_required(VERSION 3.22.1)
set(BUILD_SHARED_LIBS OFF)

if (ANDROID_ABI STREQUAL "riscv64")
    enable_language(ASM)
    set(RV64HOOK_DIR ${CMAKE_CURRENT_SOURCE_DIR}/rv64hook)
    add_library(rv64hook-static STATIC
        ${CMAKE_CURRENT_SOURCE_DIR}/rv64hook_wrap.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/rv64hook_decode.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/rv64hook_reloc.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/rv64hook_memory.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/rv64hook_handle.cpp
        ${RV64HOOK_DIR}/src/libc/memcpy_generic.cc
        ${RV64HOOK_DIR}/src/libc/syscalls.cc
        ${RV64HOOK_DIR}/src/core/function_record.cc
        ${RV64HOOK_DIR}/src/core/hook_locker.cc
        ${RV64HOOK_DIR}/src/core/logger.cc
        ${RV64HOOK_DIR}/src/core/scoped_rwx_memory.cc
        ${CMAKE_CURRENT_SOURCE_DIR}/rv64hook_trampoline_wrap.S
        ${RV64HOOK_DIR}/external/berberis/src/base/exec_region.cc
        ${RV64HOOK_DIR}/external/berberis/src/base/mmap_posix.cc
        ${RV64HOOK_DIR}/external/berberis/src/assembler/machine_code.cc
    )
    set_target_properties(rv64hook-static PROPERTIES
        CXX_STANDARD 20
        CXX_STANDARD_REQUIRED ON
        POSITION_INDEPENDENT_CODE ON
    )
    target_include_directories(rv64hook-static
        PUBLIC ${RV64HOOK_DIR}/include ${RV64HOOK_DIR}/compat
        PRIVATE
            ${CMAKE_CURRENT_SOURCE_DIR}/..
            ${RV64HOOK_DIR}/src
            ${RV64HOOK_DIR}/src/core
            ${RV64HOOK_DIR}/external/berberis/include
    )
    target_compile_definitions(rv64hook-static PRIVATE RV64HOOK_BUILD_TRAMPOLINE USE_VECTOR_EXTENSION=0)
    target_compile_options(rv64hook-static PRIVATE -w)
endif ()
if (TARGET cxx::cxx)
    target_link_libraries(rv64hook-static cxx::cxx)
endif ()
