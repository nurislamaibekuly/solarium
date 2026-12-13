cmake_minimum_required(VERSION 3.21)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
    project(Solarium VERSION 1.0.0 LANGUAGES CXX)
    set(CMAKE_CXX_STANDARD 20)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
endif()

find_package(Qt6 6.8 REQUIRED COMPONENTS Quick QuickEffects ShaderTools)
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
    qt_standard_project_setup()
endif()
qt_policy(SET QTP0001 NEW)
qt_policy(SET QTP0004 NEW)

qt_add_library(Solarium STATIC)

qt_add_qml_module(Solarium
    URI Solarium
    VERSION 1.0
    QML_FILES
        qml/LiquidGlassView.qml
        qml/LiquidGlassSlider.qml
        qml/LiquidGlassSwitch.qml
        qml/GlassPillSurface.qml
        qml/SoftShadow.qml
        qml/SolariumMaterials.js
        qml/SolariumSprings.js
)

qt_add_shaders(Solarium solarium_shaders
    GLSL "300es,330"
    PREFIX "/Solarium/shaders"
    BASE "${CMAKE_CURRENT_SOURCE_DIR}/shaders"
    FILES
        shaders/default_300es.vert
        shaders/solarium_glass.frag
        shaders/soft_shadow.frag
)

target_link_libraries(Solarium PUBLIC
    Qt6::Quick
    Qt6::QuickEffects
    Qt6::ShaderTools
)
