cmake_minimum_required(VERSION 3.22)
project(PersaArp VERSION 0.1.0)
set(CMAKE_CXX_STANDARD 17)
include(FetchContent)
FetchContent_Declare(JUCE GIT_REPOSITORY https://github.com/juce-framework/JUCE.git GIT_TAG 8.0.4 GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(JUCE)
juce_add_plugin(PersaArp
  PRODUCT_NAME "SAHRA ARP"
  COMPANY_NAME "MyStudio"
  PLUGIN_MANUFACTURER_CODE Mstd
  PLUGIN_CODE Parp
  FORMATS VST3
  IS_SYNTH TRUE
  NEEDS_MIDI_INPUT TRUE
  NEEDS_MIDI_OUTPUT TRUE
  IS_MIDI_EFFECT FALSE
  VST3_CATEGORIES Instrument Generator)
juce_add_binary_data(Logo SOURCES Source/logo.png Source/regular.ttf Source/bold.ttf)
target_sources(PersaArp PRIVATE Source/Plugin.cpp)
target_compile_definitions(PersaArp PUBLIC JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0)
target_link_libraries(PersaArp PRIVATE juce::juce_audio_utils Logo PUBLIC juce::juce_recommended_config_flags)
