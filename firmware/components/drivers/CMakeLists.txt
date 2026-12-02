# Camada Drivers: implementações concretas (mcp23017, nrf24, mpu, pcnt, mcpwm, ledc, adc1)

set(DRIVER_SRCS "")
# Adicione os arquivos .cpp aqui conforme forem criados (ex.: "src/nrf24.cpp")

idf_component_register(
    SRCS ${DRIVER_SRCS}
    INCLUDE_DIRS "."
    REQUIRES hal
    PRIV_REQUIRES driver esp_adc freertos
)
