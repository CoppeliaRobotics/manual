cmake_minimum_required(VERSION 3.12)
project(manual)

find_package(Python3 REQUIRED COMPONENTS Interpreter)

if(NOT COPPELIASIM_INCLUDE_DIR)
    if(DEFINED ENV{COPPELIASIM_ROOT_DIR})
        set(COPPELIASIM_INCLUDE_DIR $ENV{COPPELIASIM_ROOT_DIR}/programming/include)
    else()
        set(COPPELIASIM_INCLUDE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../include)
    endif()
endif()
list(APPEND CMAKE_MODULE_PATH ${COPPELIASIM_INCLUDE_DIR}/cmake)
find_package(CoppeliaSim 4.5.0.7 REQUIRED)

message(STATUS "COPPELIASIM_EXECUTABLE_TEMP=${COPPELIASIM_EXECUTABLE_TEMP}")
if(NOT EXISTS "${COPPELIASIM_EXECUTABLE_TEMP}")
    message(FATAL_ERROR "Please pass -DCOPPELIASIM_EXECUTABLE_TEMP=... pointing to a valid coppeliaSim executable.")
endif()

# Markdown counterparts of the sim-2 HTML pages (installed in docs/sim-2), plus
# the "Regular API reference" index page that links to them (docs/apiFunctions.md).
# The index is the declared output of the command (not a byproduct) so that
# install-time helper targets can build it as well.
set(MANUAL_SIM2_MD_DIR ${CMAKE_CURRENT_BINARY_DIR}/generated/docs/sim-2)
set(MANUAL_API_INDEX_MD ${CMAKE_CURRENT_BINARY_DIR}/generated/docs/apiFunctions.md)

file(GLOB_RECURSE MANUAL_DOCS_FILES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/docs/*"
)
add_custom_command(
    OUTPUT ${MANUAL_API_INDEX_MD}
    BYPRODUCTS ${MANUAL_SIM2_MD_DIR}
    DEPENDS
        ${CMAKE_CURRENT_SOURCE_DIR}/scripts/generate_md.py
        ${COPPELIASIM_INCLUDE_DIR}/sim/objects.xml
        ${COPPELIASIM_INCLUDE_DIR}/sim/functions.xml
        ${MANUAL_DOCS_FILES}
    COMMAND ${CMAKE_COMMAND} -E make_directory ${MANUAL_SIM2_MD_DIR}
    COMMAND ${Python3_EXECUTABLE}
        ${CMAKE_CURRENT_SOURCE_DIR}/scripts/generate_md.py
        --objects-xml=${COPPELIASIM_INCLUDE_DIR}/sim/objects.xml
        --functions-xml=${COPPELIASIM_INCLUDE_DIR}/sim/functions.xml
        --docs-dir=${CMAKE_CURRENT_SOURCE_DIR}/docs
        --output-dir=${MANUAL_SIM2_MD_DIR}
        --index-output=${MANUAL_API_INDEX_MD}
    COMMENT "Generating the Markdown API reference"
    VERBATIM
)

add_custom_target(genRegularApiMd ALL DEPENDS ${MANUAL_API_INDEX_MD})

coppeliasim_add_manual(license.txt SUBDIR .)
coppeliasim_add_manual_directory(docs)
coppeliasim_add_manual_directory(index)
coppeliasim_add_manual_directory(${MANUAL_SIM2_MD_DIR} SUBDIR docs)
coppeliasim_add_manual(${MANUAL_API_INDEX_MD} SUBDIR docs)
