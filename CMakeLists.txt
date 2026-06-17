cmake_minimum_required(VERSION 3.16)

project(messenger VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

find_package(Qt6 REQUIRED COMPONENTS Core Qml Quick WebSockets)

qt_standard_project_setup(REQUIRES 6.8)

qt_add_executable(appmessenger
    main.cpp
    MessengerBackend.h
    MessengerBackend.cpp
    NetworkManager.h
    NetworkManager.cpp
)

qt_add_qml_module(appmessenger
    URI messenger
    VERSION 1.0
    QML_FILES
        Main.qml
        MessageDelegate.qml
)

# Создаем ресурсы для QML файлов
qt_add_resources(appmessenger "qml_resources"
    PREFIX "/qml"
    FILES
        Main.qml
        MessageDelegate.qml
)

target_link_libraries(appmessenger
    PRIVATE Qt6::Core Qt6::Qml Qt6::Quick Qt6::WebSockets
)

# Qt for iOS sets MACOSX_BUNDLE_GUI_IDENTIFIER automatically since Qt 6.1.
# If you are developing for iOS or macOS you should consider setting an
# explicit, fixed bundle identifier manually though.
set_target_properties(appmessenger PROPERTIES
#    MACOSX_BUNDLE_GUI_IDENTIFIER com.example.appmessenger
    MACOSX_BUNDLE_BUNDLE_VERSION ${PROJECT_VERSION}
    MACOSX_BUNDLE_SHORT_VERSION_STRING ${PROJECT_VERSION_MAJOR}.${PROJECT_VERSION_MINOR}
    MACOSX_BUNDLE TRUE
    WIN32_EXECUTABLE TRUE
)

include(GNUInstallDirs)
install(TARGETS appmessenger
    BUNDLE DESTINATION .
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
