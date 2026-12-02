# Camada Comms: RadioRxService, UdpTelemetry, UdpParamServer, UsbConsole

set(COMMS_SRCS "")
# Adicione os arquivos .cpp aqui conforme forem criados (ex.: "radio_rx_service.cpp")

idf_component_register(
    SRCS ${COMMS_SRCS}
    INCLUDE_DIRS "."
    REQUIRES hal protocol services
    PRIV_REQUIRES esp_wifi esp_netif lwip esp_event freertos
)
