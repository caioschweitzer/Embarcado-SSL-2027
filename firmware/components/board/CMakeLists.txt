# Camada Board: pinout.hpp + SslBoardV1 (conecta drivers às interfaces HAL)

set(BOARD_SRCS "")
# Adicione os arquivos .cpp aqui conforme forem criados (ex.: "ssl_board_v1.cpp")

idf_component_register(
    SRCS ${BOARD_SRCS}
    INCLUDE_DIRS "."
    REQUIRES hal
    PRIV_REQUIRES drivers
)
