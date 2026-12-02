# Componente compartilhado (structs binárias + CRC)
# Exposto como componente ESP-IDF no firmware e biblioteca C++20 INTERFACE no host.

if(ESP_PLATFORM)
    idf_component_register(
        INCLUDE_DIRS "include"
    )
else()
    add_library(ssl_protocol INTERFACE)
    target_include_directories(ssl_protocol INTERFACE
        "${CMAKE_CURRENT_SOURCE_DIR}/include"
    )
    target_compile_features(ssl_protocol INTERFACE cxx_std_20)
endif()
