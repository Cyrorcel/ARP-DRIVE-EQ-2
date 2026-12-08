cmake_minimum_required(VERSION 3.22)

set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64" CACHE STRING "")
set(CMAKE_OSX_DEPLOYMENT_TARGET "11.0" CACHE STRING "")

project(ARPDriveEQ2 VERSION 2.1.0)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
FetchContent_Declare(JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.4
    GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(JUCE)

juce_add_plugin(ARPDriveEQ2
    # Nom affiché comme "fabricant" dans Reaper : changez-le à votre convenance
    COMPANY_NAME "Home Studio"
    BUNDLE_ID com.homestudio.arpdriveeq2
    PLUGIN_MANUFACTURER_CODE Arpq
    PLUGIN_CODE ArD2
    FORMATS VST3
    PRODUCT_NAME "ARP DRIVE EQ 2"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    COPY_PLUGIN_AFTER_BUILD TRUE
    VST3_CATEGORIES Fx EQ)

target_sources(ARPDriveEQ2 PRIVATE
    PluginProcessor.cpp
    PluginEditor.cpp)

target_compile_definitions(ARPDriveEQ2 PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)

target_link_libraries(ARPDriveEQ2
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags)
