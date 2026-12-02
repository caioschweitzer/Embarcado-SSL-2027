# Camada HAL: interfaces puras (IMotorBank, IEncoderBank, IImu, IRadioRx...) + Mocks
# Header-only por padrão; não deve depender de drivers concretos nem de APIs de hardware do ESP-IDF.

idf_component_register(
    INCLUDE_DIRS "."
    REQUIRES protocol
)
