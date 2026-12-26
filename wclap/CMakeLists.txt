# Slide as a WCLAP: the original's plugin and page, see circuit-forge/cmake/circuit-forge.cmake.
cmake_minimum_required(VERSION 3.25)
project(slide-wclap VERSION 0.2.0 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
get_filename_component(PLUGIN "${CMAKE_CURRENT_LIST_DIR}/.." ABSOLUTE)
set(CIRCUIT_FORGE "${PLUGIN}/../circuit-forge" CACHE PATH "circuit-forge checkout")
set(CIRCUIT_FORGE_EXCEPTIONS OFF CACHE BOOL "Nothing here throws or catches")
include("${CIRCUIT_FORGE}/cmake/circuit-forge.cmake")

# The author's template, a submodule at the version the original's CMakeLists.txt downloads (v0.4.0). Only core and webview are used.
set(TEMPLATE "${CMAKE_CURRENT_LIST_DIR}/char-clap-template/libs")
set(CHARDSP "${PLUGIN}/libs/chardsp")

set(BUNDLE "${CMAKE_BINARY_DIR}/slide.wclap")
add_executable(slide_module "${PLUGIN}/entry.cpp" "${PLUGIN}/plugin.cpp"
    "${TEMPLATE}/core/messages.cpp" "${TEMPLATE}/core/resources.cpp" "${TEMPLATE}/webview/gui.cpp")
target_include_directories(slide_module PRIVATE "${PLUGIN}" "${PLUGIN}/dsp" "${TEMPLATE}" "${CIRCUIT_FORGE_CLAP}" "${CHARDSP}")
circuit_forge_module(slide_module BUNDLE "${BUNDLE}")

# The page: resources/ as it is, and the template's messages.js where the original's build puts it
file(GLOB_RECURSE files RELATIVE "${PLUGIN}/resources" CONFIGURE_DEPENDS "${PLUGIN}/resources/page/*")
set(shipped "")
foreach(file ${files})
    add_custom_command(OUTPUT "${BUNDLE}/${file}" DEPENDS "${PLUGIN}/resources/${file}"
        COMMAND ${CMAKE_COMMAND} -E copy "${PLUGIN}/resources/${file}" "${BUNDLE}/${file}" VERBATIM)
    list(APPEND shipped "${BUNDLE}/${file}")
endforeach()
set(messages "${BUNDLE}/page/lib/messages.js")
add_custom_command(OUTPUT "${messages}" DEPENDS "${TEMPLATE}/webview/js/messages.js"
    COMMAND ${CMAKE_COMMAND} -E copy "${TEMPLATE}/webview/js/messages.js" "${messages}" VERBATIM)
add_custom_target(page ALL DEPENDS ${shipped} "${messages}")
