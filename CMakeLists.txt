cmake_minimum_required(VERSION 3.16 FATAL_ERROR)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

project(rid-transmitter VERSION 0.1 LANGUAGES C CXX)

add_compile_options(-Wall -Werror -Wunused -Wextra -Wno-address-of-packed-member)

# Assumes MAVSDK system wide install
list(APPEND CMAKE_PREFIX_PATH "/usr/local/MAVSDK/install")
find_package(MAVSDK 3 REQUIRED)

# Include bluez
find_package(PkgConfig REQUIRED)
pkg_check_modules(BLUEZ REQUIRED IMPORTED_TARGET bluez)

# Create executable
add_executable(${PROJECT_NAME}
    libraries/opendroneid-core-c/libopendroneid/opendroneid.c
    src/Bluetooth/Bluetooth.cpp
    src/Bluetooth/BluetoothLegacy.cpp
    src/Bluetooth/print_bt_features.c
    src/Transmitter/Transmitter.cpp
    src/main.cpp
)

target_include_directories(${PROJECT_NAME} PRIVATE
    src/misc
    src/Bluetooth
    src/Transmitter
    libraries/tomlplusplus/
    libraries/opendroneid-core-c/libopendroneid
)

target_link_libraries(${PROJECT_NAME}
    MAVSDK::mavsdk
    PkgConfig::BLUEZ
)

# set_target_properties(${PROJECT_NAME} PROPERTIES
#     INSTALL_RPATH "$ORIGIN/../lib"
#     BUILD_WITH_INSTALL_RPATH TRUE
# )

include(GNUInstallDirs)

# Optionally detect XDG paths if not overridden
if(NOT DEFINED XDG_CONFIG_HOME)
    set(XDG_CONFIG_HOME "$ENV{XDG_CONFIG_HOME}")
    if(NOT XDG_CONFIG_HOME)
        set(XDG_CONFIG_HOME "$ENV{HOME}/.config")
    endif()
endif()

if(NOT DEFINED XDG_DATA_HOME)
    set(XDG_DATA_HOME "$ENV{XDG_DATA_HOME}")
    if(NOT XDG_DATA_HOME)
        set(XDG_DATA_HOME "$ENV{HOME}/.local/share")
    endif()
endif()


# Binary install path: use user-local bin by default
set(INSTALL_BIN_DIR "${CMAKE_INSTALL_BINDIR}")
if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    set(CMAKE_INSTALL_PREFIX "$ENV{HOME}/.local" CACHE PATH "Install prefix" FORCE)
endif()

# Install the executable
install(TARGETS ${PROJECT_NAME}
    # RUNTIME DESTINATION "${INSTALL_BIN_DIR}"
)
