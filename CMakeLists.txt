cmake_minimum_required(VERSION 3.10)
project(SGXProject)

# SGX SDK Settings
if(NOT DEFINED ENV{SGX_SDK})
    set(SGX_SDK "/opt/intel/sgxsdk")
else()
    set(SGX_SDK $ENV{SGX_SDK})
endif()

# SGX Mode (HW or SIM)
if(NOT DEFINED SGX_MODE)
    if(DEFINED ENV{SGX_MODE})
        set(SGX_MODE $ENV{SGX_MODE})
    else()
        set(SGX_MODE "HW")
    endif()
endif()

# SGX Debug flag
if(NOT DEFINED SGX_DEBUG)
    if(DEFINED ENV{SGX_DEBUG})
        set(SGX_DEBUG $ENV{SGX_DEBUG})
    else()
        set(SGX_DEBUG "1")
    endif()
endif()

# SGX Prerelease flag
if(NOT DEFINED SGX_PRERELEASE)
    if(DEFINED ENV{SGX_PRERELEASE})
        set(SGX_PRERELEASE $ENV{SGX_PRERELEASE})
    else()
        set(SGX_PRERELEASE "0")
    endif()
endif()

# Check for conflicting debug settings
if(SGX_DEBUG EQUAL 1 AND SGX_PRERELEASE EQUAL 1)
    message(FATAL_ERROR "Cannot set SGX_DEBUG and SGX_PRERELEASE at the same time!")
endif()

# Detect architecture
execute_process(COMMAND getconf LONG_BIT OUTPUT_VARIABLE LONG_BIT OUTPUT_STRIP_TRAILING_WHITESPACE)
if(LONG_BIT EQUAL 32 OR CMAKE_CXX_FLAGS MATCHES "-m32")
    set(SGX_ARCH "x86")
else()
    set(SGX_ARCH "x64")
endif()

# Set architecture-specific variables
if(SGX_ARCH STREQUAL "x86")
    set(SGX_ARCH_FLAGS "-m32")
    set(SGX_LIBRARY_PATH "${SGX_SDK}/lib")
    set(SGX_ENCLAVE_SIGNER "${SGX_SDK}/bin/x86/sgx_sign")
    set(SGX_EDGER8R "${SGX_SDK}/bin/x86/sgx_edger8r")
else()
    set(SGX_ARCH_FLAGS "-m64")
    set(SGX_LIBRARY_PATH "${SGX_SDK}/lib64")
    set(SGX_ENCLAVE_SIGNER "${SGX_SDK}/bin/x64/sgx_sign")
    set(SGX_EDGER8R "${SGX_SDK}/bin/x64/sgx_edger8r")
endif()

# Common compiler flags as lists
set(SGX_COMMON_FLAGS_LIST
    ${SGX_ARCH_FLAGS}
    -Wall
    -Wextra
    -Winit-self
    -Wpointer-arith
    -Wreturn-type
    -Waddress
    -Wsequence-point
    -Wformat-security
    -Wmissing-include-dirs
    -Wfloat-equal
    -Wundef
    -Wshadow
    -Wcast-align
    -Wcast-qual
    -Wconversion
    -Wredundant-decls
)

# Debug/Release optimization flags
if(SGX_DEBUG EQUAL 1)
    list(APPEND SGX_COMMON_FLAGS_LIST -O0 -g)
else()
    list(APPEND SGX_COMMON_FLAGS_LIST -O2)
endif()

# C-specific flags
set(SGX_COMMON_CFLAGS_LIST ${SGX_COMMON_FLAGS_LIST}
    -Wjump-misses-init
    -Wstrict-prototypes
    -Wunsuffixed-float-constants
)

# C++-specific flags
set(SGX_COMMON_CXXFLAGS_LIST ${SGX_COMMON_FLAGS_LIST}
    -Wnon-virtual-dtor
    -std=c++11
)

# Build mode determination
if(SGX_MODE STREQUAL "HW")
    if(SGX_DEBUG EQUAL 1)
        set(BUILD_MODE "HW_DEBUG")
    elseif(SGX_PRERELEASE EQUAL 1)
        set(BUILD_MODE "HW_PRERELEASE")
    else()
        set(BUILD_MODE "HW_RELEASE")
    endif()
else()
    if(SGX_DEBUG EQUAL 1)
        set(BUILD_MODE "SIM_DEBUG")
    elseif(SGX_PRERELEASE EQUAL 1)
        set(BUILD_MODE "SIM_PRERELEASE")
    else()
        set(BUILD_MODE "SIM_RELEASE")
    endif()
endif()

message(STATUS "Build mode: ${BUILD_MODE}")

# Set library names based on mode
if(SGX_MODE STREQUAL "HW")
    set(URTS_LIB_NAME "sgx_urts")
    set(TRTS_LIB_NAME "sgx_trts")
    set(SERVICE_LIB_NAME "sgx_tservice")
else()
    set(URTS_LIB_NAME "sgx_urts_sim")
    set(TRTS_LIB_NAME "sgx_trts_sim")
    set(SERVICE_LIB_NAME "sgx_tservice_sim")
endif()
set(CRYPTO_LIB_NAME "sgx_tcrypto")

# ================ App Configuration ================

# App source files
set(APP_SRC_FILES
    App/App.cpp
)

# App include paths
set(APP_INCLUDE_PATHS
    ${CMAKE_CURRENT_SOURCE_DIR}/App
    ${SGX_SDK}/include
)

# App compile flags as list
set(APP_C_FLAGS_LIST
    -fPIC
    -Wno-attributes
)

if(SGX_DEBUG EQUAL 1)
    list(APPEND APP_C_FLAGS_LIST -DDEBUG -UNDEBUG -UEDEBUG)
elseif(SGX_PRERELEASE EQUAL 1)
    list(APPEND APP_C_FLAGS_LIST -DNDEBUG -DEDEBUG -UDEBUG)
else()
    list(APPEND APP_C_FLAGS_LIST -DNDEBUG -UEDEBUG -UDEBUG)
endif()

# ================ Enclave Configuration ================

# Enclave source files
set(ENCLAVE_SRC_FILES
    Enclave/Enclave.cpp
)

# Enclave include paths
set(ENCLAVE_INCLUDE_PATHS
    ${CMAKE_CURRENT_SOURCE_DIR}/Enclave
    ${SGX_SDK}/include
    ${SGX_SDK}/include/tlibc
    ${SGX_SDK}/include/libcxx
)

# Enclave compile flags as list
set(ENCLAVE_C_FLAGS_LIST
    -nostdinc
    -fvisibility=hidden
    -fpie
    -ffunction-sections
    -fdata-sections
)

# Check GCC version for stack protector flag
execute_process(COMMAND ${CMAKE_C_COMPILER} -dumpversion OUTPUT_VARIABLE GCC_VERSION OUTPUT_STRIP_TRAILING_WHITESPACE)
if(GCC_VERSION VERSION_LESS "4.9")
    list(APPEND ENCLAVE_C_FLAGS_LIST -fstack-protector)
else()
    list(APPEND ENCLAVE_C_FLAGS_LIST -fstack-protector-strong)
endif()

set(ENCLAVE_CXX_FLAGS_LIST ${ENCLAVE_C_FLAGS_LIST} -nostdinc++)

# Enclave link flags as a list
set(ENCLAVE_LINK_FLAGS_LIST
    -Wl,-z,relro,-z,now,-z,noexecstack
    -Wl,--no-undefined
    -nostdlib
    -nodefaultlibs
    -nostartfiles
    -L${SGX_LIBRARY_PATH}
    -Wl,--whole-archive
    -l${TRTS_LIB_NAME}
    -Wl,--no-whole-archive
    -Wl,--start-group
    -lsgx_tstdc
    -lsgx_tcxx
    -l${CRYPTO_LIB_NAME}
    -l${SERVICE_LIB_NAME}
    -Wl,--end-group
    -Wl,-Bstatic
    -Wl,-Bsymbolic
    -Wl,--no-undefined
    -Wl,-pie,-eenclave_entry
    -Wl,--export-dynamic
    -Wl,--defsym,__ImageBase=0
    -Wl,--gc-sections
    -Wl,--version-script=${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.lds
)

# Output names
set(APP_NAME "app")
set(ENCLAVE_NAME "enclave.so")
set(SIGNED_ENCLAVE_NAME "enclave.signed.so")
set(ENCLAVE_CONFIG_FILE "${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.config.xml")

# ================ EDL Processing ================

# Custom command to generate untrusted proxy files
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.h ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.c
    COMMAND ${SGX_EDGER8R} --untrusted ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.edl
            --search-path ${CMAKE_CURRENT_SOURCE_DIR}/Enclave
            --search-path ${SGX_SDK}/include
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/App
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.edl
    COMMENT "Generating untrusted proxy files"
)

# Custom command to generate trusted proxy files
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.h ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.c
    COMMAND ${SGX_EDGER8R} --trusted ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.edl
            --search-path ${CMAKE_CURRENT_SOURCE_DIR}/Enclave
            --search-path ${SGX_SDK}/include
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/Enclave
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.edl
    COMMENT "Generating trusted proxy files"
)

# ================ App Build ================

# Create App executable
add_executable(${APP_NAME}
    ${APP_SRC_FILES}
    ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.c
)

# Set App properties
target_include_directories(${APP_NAME} PRIVATE ${APP_INCLUDE_PATHS})

# Set compile options for C and C++ separately
set_property(SOURCE ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.c 
    PROPERTY COMPILE_OPTIONS ${SGX_COMMON_CFLAGS_LIST} ${APP_C_FLAGS_LIST})

foreach(src_file ${APP_SRC_FILES})
    set_property(SOURCE ${src_file} 
        PROPERTY COMPILE_OPTIONS ${SGX_COMMON_CXXFLAGS_LIST} ${APP_C_FLAGS_LIST})
endforeach()

target_link_libraries(${APP_NAME} 
    -L${SGX_LIBRARY_PATH} 
    -l${URTS_LIB_NAME} 
    -lpthread
)

# Ensure untrusted files are generated before compiling App
add_custom_target(generate_untrusted
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.h ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.c
)
add_dependencies(${APP_NAME} generate_untrusted)

# ================ Enclave Build ================

# Create custom target for enclave instead of using add_library
# This gives us more control over the compilation and linking process

# Compile Enclave C++ files
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/Enclave.o
    COMMAND ${CMAKE_CXX_COMPILER} ${SGX_COMMON_CXXFLAGS_LIST} ${ENCLAVE_CXX_FLAGS_LIST}
            -I${CMAKE_CURRENT_SOURCE_DIR}/Enclave
            -I${SGX_SDK}/include
            -I${SGX_SDK}/include/tlibc
            -I${SGX_SDK}/include/libcxx
            -c ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.cpp
            -o ${CMAKE_CURRENT_BINARY_DIR}/Enclave.o
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave.cpp
            ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.h
    COMMENT "Compiling Enclave.cpp"
)

# Compile Enclave_t.c
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/Enclave_t.o
    COMMAND ${CMAKE_C_COMPILER} ${SGX_COMMON_CFLAGS_LIST} ${ENCLAVE_C_FLAGS_LIST}
            -I${CMAKE_CURRENT_SOURCE_DIR}/Enclave
            -I${SGX_SDK}/include
            -I${SGX_SDK}/include/tlibc
            -c ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.c
            -o ${CMAKE_CURRENT_BINARY_DIR}/Enclave_t.o
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.c
    COMMENT "Compiling Enclave_t.c"
)

# Link enclave
add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/${ENCLAVE_NAME}
    COMMAND ${CMAKE_CXX_COMPILER}
            ${CMAKE_CURRENT_BINARY_DIR}/Enclave_t.o
            ${CMAKE_CURRENT_BINARY_DIR}/Enclave.o
            -o ${CMAKE_CURRENT_BINARY_DIR}/${ENCLAVE_NAME}
            ${ENCLAVE_LINK_FLAGS_LIST}
    DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/Enclave_t.o
            ${CMAKE_CURRENT_BINARY_DIR}/Enclave.o
    COMMENT "Linking enclave"
)

add_custom_target(enclave_unsigned ALL
    DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/${ENCLAVE_NAME}
)

# Ensure trusted files are generated first
add_custom_target(generate_trusted
    DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.h 
            ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.c
)

add_dependencies(enclave_unsigned generate_trusted)

# ================ Enclave Signing ================

if(BUILD_MODE STREQUAL "HW_RELEASE")
    # In HW_RELEASE mode, don't auto-sign
    add_custom_target(enclave_signed ALL
        DEPENDS enclave_unsigned
        COMMENT "Enclave built but not signed. Please sign manually with: ${SGX_ENCLAVE_SIGNER} sign -key <your_key> -enclave ${ENCLAVE_NAME} -out ${SIGNED_ENCLAVE_NAME} -config ${ENCLAVE_CONFIG_FILE}"
    )
else()
    # Auto-sign with test key for non-release builds
    add_custom_command(
        OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/${SIGNED_ENCLAVE_NAME}
        COMMAND ${SGX_ENCLAVE_SIGNER} sign 
                -key ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_private_test.pem
                -enclave ${CMAKE_CURRENT_BINARY_DIR}/${ENCLAVE_NAME}
                -out ${CMAKE_CURRENT_BINARY_DIR}/${SIGNED_ENCLAVE_NAME}
                -config ${ENCLAVE_CONFIG_FILE}
        DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/${ENCLAVE_NAME}
        COMMENT "Signing enclave with test key"
    )
    
    add_custom_target(enclave_signed ALL
        DEPENDS ${CMAKE_CURRENT_BINARY_DIR}/${SIGNED_ENCLAVE_NAME}
    )
endif()

# ================ Clean Target ================

add_custom_target(clean-generated
    COMMAND ${CMAKE_COMMAND} -E remove 
            ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.h
            ${CMAKE_CURRENT_SOURCE_DIR}/App/Enclave_u.c
            ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.h
            ${CMAKE_CURRENT_SOURCE_DIR}/Enclave/Enclave_t.c
            ${CMAKE_CURRENT_BINARY_DIR}/Enclave.o
            ${CMAKE_CURRENT_BINARY_DIR}/Enclave_t.o
    COMMENT "Cleaning generated files"
)

# ================ Run Target ================

if(NOT BUILD_MODE STREQUAL "HW_RELEASE")
    add_custom_target(run
        COMMAND ${CMAKE_CURRENT_BINARY_DIR}/${APP_NAME}
        DEPENDS ${APP_NAME} enclave_signed
        WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
        COMMENT "Running ${APP_NAME} [${SGX_MODE}|${SGX_ARCH}]"
    )
endif()

# ================ Print Configuration ================

message(STATUS "SGX_SDK: ${SGX_SDK}")
message(STATUS "SGX_MODE: ${SGX_MODE}")
message(STATUS "SGX_ARCH: ${SGX_ARCH}")
message(STATUS "SGX_DEBUG: ${SGX_DEBUG}")
message(STATUS "BUILD_MODE: ${BUILD_MODE}")