# Camada Services: ControlLoop (Cinemática + PID), KickerFsm, Safety, ParamRegistry
# Depende apenas de hal e protocol (nunca de drivers ou board).

set(SERVICES_SRCS "")
# Adicione os arquivos .cpp aqui conforme forem criados (ex.: "control_loop.cpp")

idf_component_register(
    SRCS ${SERVICES_SRCS}
    INCLUDE_DIRS "."
    REQUIRES hal protocol
    PRIV_REQUIRES freertos nvs_flash
)
