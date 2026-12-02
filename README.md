# Robô SSL — Sistema Embarcado (`ESP32-S3`)

Este repositório reúne o código-fonte, os protocolos de comunicação e a documentação do sistema embarcado de um robô de futebol da categoria **RoboCup Small Size League (SSL)**. 

O projeto é estruturado como um **monorepo** em **Embedded C++20** sobre **ESP-IDF + FreeRTOS**, contendo:
* **`firmware/`**: Firmware principal embarcado na `ESP32-S3`.
* **`base_station/`**: Firmware da ponte transmissora (`USB/Serial ↔ nRF24L01+`) e ferramentas de host (telemetria e parâmetros via UDP).
* **`protocol/`**: Estruturas binárias compartilhadas entre o robô e a estação base.
* **`docs/`**: Documentação de arquitetura, requisitos, checklist de hardware, roadmap e guia de *onboarding*.

---

## Arquitetura de Software e Divisão de `components/`

No ESP-IDF, cada pasta dentro de `firmware/components/` funciona como uma biblioteca independente com seu próprio `CMakeLists.txt`. 
### Mapa de Dependências

```text
          [ main ]  
         /   |    \
        v    v     v
   [board] [comms] [services]
      |       \     /   |
      v        v   v    v
  [drivers]--->[hal]  [protocol]
```

### Papel de cada camada

| Componente      | Responsabilidade                                                      | O que tem dentro                                                                                                                            | Depende de                                            |
| :-------------- | :-------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------- |
| **`protocol/`** | Contratos de dados binários compartilhados entre robô e estação base. | Structs empacotadas (`NrfCommandPacket`, `UdpTelemetryPacket`, mensagens de parâmetros) e funções de CRC.                                   | Apenas C++ padrão (`<cstdint>`).                      |
| **`hal/`**      | Contratos abstratos de hardware do robô (interfaces puras em C++).    | `IMotorBank`, `IEncoderBank`, `IImu`, `IRadioRx`, `IKickerHw`, `IBoardSensors` e implementações `Mock` para testes sem PCB.                 | Nada (zero dependência de ESP-IDF).                   |
| **`drivers/`**  | Implementação concreta dos CIs e periféricos da ESP32-S3.             | `Mcp23017Driver` (`I2C0` com mutex RAII), `Nrf24Driver` (`SPI2`), `MpuDriver` (`I2C1`), `PcntEncoderBank`, `PwmMcpMotorBank`, `AdcSensors`. | `hal`, drivers nativos do ESP-IDF.                    |
| **`board/`**    | Mapeamento físico da PCB (único lugar que conhece números de GPIO).   | `pinout.hpp` (espelho da planilha de pinout) e `SslBoardV1` (inicializa barramentos e instancia os drivers reais).                          | `hal`, `drivers`.                                     |
| **`services/`** | Regras de negócio, matemática e estado do robô.                       | `ControlService` (cinemática + 4 PIDs + malha angular), `KickerFsm`, `SafetyWatchdog` e `ParamRegistry` (RAM + NVS).                        | `hal`, `protocol`, `freertos`, `nvs_flash`.           |
| **`comms/`**    | Frontends de comunicação e diagnóstico.                               | `RadioRxService`, `UdpTelemetry`, `UdpParamServer` e `UsbConsole` (`esp_console`).                                                          | `hal`, `protocol`, `services`, `esp_wifi`, `console`. |
| **`main/`**     | *Composition Root* (ponto de entrada `app_main`).                     | Instancia `SslBoardV1` (ou `MockBoard`), injeta as interfaces da `hal` nos `services` e `comms` e cria as tasks no Core 0 e Core 1.         | `board`, `services`, `comms`.                         |


---

## Estrutura do Repositório

```text
ssl-robot-embedded/
├── .devcontainer/       # Ambiente reproduzível (Docker + ESP-IDF fixo)
├── .github/             # Workflows de CI (idf.py build) e templates de Issue
├── docs/                # Arquitetura, Requisitos, Hardware, Roadmap e Onboarding
├── protocol/            # Structs binárias compartilhadas (Robô <-> Estação Base)
├── firmware/            # Projeto principal ESP-IDF (ESP32-S3, Embedded C++20)
├── base_station/        # Ponte USB-nRF24 e ferramentas Python (UDP / testes 60 Hz)
└── scripts/             # Setup Linux (udev) e automação de issues no GitHub
```

---