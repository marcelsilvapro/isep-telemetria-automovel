# Sistema de Telemetria Automóvel — LABSI

![Estado](https://img.shields.io/badge/Estado-Em%20Desenvolvimento-F59E0B?style=flat-square)
![Hardware](https://img.shields.io/badge/MCU-ATmega328P%20%2B%20ESP8266-0EA5E9?style=flat-square)
![Comunicação](https://img.shields.io/badge/Telemetria-MQTT%20%C2%B7%20Node--RED%20%C2%B7%20SQLite-6366F1?style=flat-square)

> **Nota:** Este projeto encontra-se **atualmente em desenvolvimento** no âmbito da unidade curricular **LABSI (Laboratório de Sistemas)** da **Licenciatura em Engenharia Eletrotécnica e de Computadores (LEEC)** no **ISEP** (2026/2027). A arquitetura de sensores, firmware, comunicações, dashboard e relatórios encontra-se funcional em protótipo (*breadboard*), estando agora em curso a etapa de **compactação final (PCB dedicada, alimentação interna por powerbank e caixa impressa em 3D)**.

Sistema embebido e IoT para **recolha, processamento, transmissão e análise em tempo real** de parâmetros cinemáticos, geográficos e térmicos de um veículo, combinando programação *bare-metal* em C (**ATmega328P**), conectividade Wi-Fi/MQTT e interface local OLED (**ESP8266**), dashboard interativo (**Node-RED**), persistência relacional (**SQLite**), deteção automática de acidentes e geração de relatórios de condução em PDF.

---

## Estado do Projeto (Em Desenvolvimento)

- [x] **Aquisição de sensores em C *bare-metal* (ATmega328P, 16 MHz):** IMU **MPU6050** (I2C, 40 amostras/pacote), GPS **NEO-6M** (UART configurado via comandos binários UBX a 5 Hz em modo *Automotive*), sensor térmico **LM35Z** (ADC0 com referência interna de 1,1 V) e monitorização de bateria (ADC1).
- [x] **Controlo térmico autónomo:** regulação de ventoinha 5 V DC por **PWM de 10 bits (Timer1)** com driver MOSFET e díodo *flyback*, histerese térmica (liga ≥ 20 °C, desliga < 19 °C) e impulso inicial de arranque a 100%, independente da ligação Wi-Fi.
- [x] **Ponte sem fios & Painel OLED (ESP8266):** envio de telemetria JSON a **5 Hz** via **MQTT** (Broker Mosquitto), portal cativo **WiFiManager** (`ESP-Telemetry-Setup` em `192.168.4.1`) com persistência em EEPROM, *Last Will* / *heartbeat* e display **OLED 128×64** (I2C 400 kHz).
- [x] **Dashboard & Base de Dados (Node-RED + SQLite):** mapa GPS em tempo real, indicadores de velocidade, temperatura, *yaw* e forças G (X/Y/Z), análise de curvas ($R = v/\omega$), filtro inteligente GPS+IMU e base de dados SQLite com catálogo de **25 374 veículos**.
- [x] **Segurança & Relatório Automático (*Trip Debrief*):** deteção de impactos (≥ 3,5 G) ou capotamento com alertas imediatos por **Email e Telegram** (incluindo link Google Maps) e envio automático de relatório técnico em PDF no fim de cada sessão.
- [ ] **Desenho e fabrico da PCB dedicada** (substituindo a *breadboard* de prototipagem para maior robustez e redução de ruído).
- [ ] **Integração da powerbank interna de 5 V** para autonomia energética total no veículo.
- [ ] **Modelação e impressão 3D da caixa final** (grelha de ventilação, janela térmica para o LM35Z, abertura para antena GPS e janela para o ecrã OLED).
- [ ] **Testes finais em estrada** na versão compactada e validação dos canais modulares de expansão.
- [ ] **Relatório final em formato HTML** (design próprio respeitando a estrutura de LABSI: *Introdução, Arquitetura, Hardware, Software, Resultados, Conclusões e Referências*) e vídeo de demonstração.

---

## Arquitetura do Sistema

O sistema está estruturado em quatro blocos principais — desde a aquisição física de sensores até ao servidor local e geração de relatórios:

![Diagrama de Blocos do Sistema](docs/images/diagrama_blocos.png)

### 1. Firmware *Bare-Metal* — ATmega328P (`firmware/atmega328p/atmega328.c`)
- Programação direta sobre registos em **C (`avr-gcc`)** com cristal externo de **16 MHz**.
- Ciclo determinístico de **5 Hz** (1 pacote JSON a cada 200 ms) com leitura da IMU a cada 5 ms (média de 40 amostras).
- Configuração binária **UBX** do módulo GPS NEO-6M em `PROGMEM` (5 Hz, 115200 bps, modo *Automotive*, apenas trama RMC com validação de *checksum* NMEA) e relógio local de Portugal (UTC com mudança automática de hora de verão/inverno).
- Transmissão UART0 não-bloqueante por interrupção (`USART_UDRE`), *timeout* de segurança no barramento I2C contra vibrações/maus contactos e máquina de estados no ADC para alternar com estabilidade entre `1,1 V` (LM35Z) e `5 V` (bateria).
- Controlo PWM da ventoinha de arrefecimento com histerese térmica e 11 patamares de velocidade.

### 2. Ponte Wi-Fi / MQTT & Display OLED — ESP8266 (`firmware/esp8266/esp8266.cpp`)
- Recebe a trama JSON do ATmega328P (com adaptação lógica 5 V → 3,3 V), publica no tópico `isep/labsis/telemetry_01` a 5 Hz e gere estado `ONLINE`/`OFFLINE` (*Last Will*) e *heartbeat* de diagnóstico a cada 10 s.
- Caso falhe a ligação à rede ou ao broker, ativa automaticamente o **AP Portal Mode (`ESP-Telemetry-Setup` — `192.168.4.1`)** para reconfiguração de Wi-Fi e IP do broker MQTT (guardados em EEPROM).
- Atualiza o ecrã **OLED 128×64** a 5 Hz com sinal Wi-Fi (RSSI), estado do broker, nível de bateria, estado GPS, temperatura e velocidade.

| Painel OLED em Operação | Modo AP Portal (WiFiManager) |
| :---: | :---: |
| ![Painel OLED Telemetria](docs/images/oled_telemetria.png) | ![Modo AP Portal OLED](docs/images/oled_ap_portal.jpg) |

### 3. Dashboard, Fluxo Node-RED & Base de Dados SQLite (`nodered/` e `database/`)
- **Dashboard em Tempo Real:** mapa GPS com seguimento automático, velocidade, temperatura, *yaw rate*, forças G em X/Y/Z, classificação dinâmica de curvas e seleção de piloto/veículo (com catálogo de **25 374 modelos** e massa total configurável).

![Dashboard Node-RED em Tempo Real](docs/images/dashboard_live.png)

![Catálogo de Veículos](docs/images/catalogo_veiculos.png)

- **Fluxo de Dados & Persistência:** 8 grupos de fluxos em Node-RED (ingestão MQTT, filtragem GPS+IMU, cinemática, segurança/alertas, gestão de frota/pilotos e gravação de sessões a 5 Hz em 5 tabelas SQLite).

| Fluxo Node-RED | Modelo Relacional SQLite |
| :---: | :---: |
| ![Fluxo Node-RED](docs/images/nodered_fluxo.png) | ![Modelo da Base de Dados SQLite](docs/images/modelo_sqlite.jpg) |

### 4. Deteção de Acidentes & Relatório Automático de Viagem (*Trip Debrief*)
- **Segurança:** monitorização contínua de impactos (`≥ 3,5 G`) e capotamento (`> 120 °/s` ou inversão), disparando alertas por **Email e Telegram** com dados do condutor, veículo, velocidade e localização no Google Maps (*cooldown* de 60 s).
- **Relatório PDF Automático (`nodered/generate_trip_debrief.js`):** ao terminar a sessão, gera e envia por email um relatório completo com pontuação de condução (0–100 / A+…F), diagrama G-G (círculo de atrito de Kamm), 5 pilares de condução, mapa do percurso e registo de incidentes com *reverse geocoding*.

| Resumo de Telemetria & Diagrama G-G | Trajetória GPS & Incident Log |
| :---: | :---: |
| ![Resumo do Relatório PDF](docs/images/debrief_resumo.png) | ![Trajetória GPS e Incidentes](docs/images/debrief_trajetoria.png) |

| Alerta de Acidente (Email) | Envio Automático do Relatório |
| :---: | :---: |
| ![Alerta de Acidente](docs/images/alerta_acidente.png) | ![Email Relatório de Percurso](docs/images/email_debrief.png) |

---

## Estrutura do Repositório

```text
isep-telemetria-automovel/
├── firmware/
│   ├── atmega328p/
│   │   └── atmega328.c                         # Firmware C bare-metal (16 MHz, I2C, UART UBX, ADC, PWM)
│   └── esp8266/
│       └── esp8266.cpp                         # Ponte UART → MQTT, WiFiManager e OLED 128×64
├── nodered/
│   ├── flows.json                              # Fluxos e dashboard Node-RED
│   └── generate_trip_debrief.js                # Motor Node.js de geração de relatório PDF e CSV
├── database/
│   ├── schema.sql                              # Esquema relacional SQLite (5 tabelas)
│   └── labsis_telemetry_seed.db                # Base de dados inicial com catálogo de 25 374 veículos
├── docs/
│   ├── Especificacao_Telemetria_Automovel.pdf  # Documento de especificação do projeto
│   ├── Diagrama_Blocos.pdf                     # Diagrama de blocos vetorial (PT)
│   └── images/                                 # Capturas do dashboard, OLED, fluxos e relatórios
├── .gitignore
└── README.md
```

---

## Tecnologias e Hardware

- **Hardware & Eletrónica:** ATmega328P (16 MHz), ESP8266, IMU MPU6050 (I2C), GPS u-blox NEO-6M (UART/UBX), Sensor de Temperatura LM35Z (ADC), OLED 128×64 (I2C), Driver MOSFET + Díodo *Flyback* + Ventoinha 5 V DC
- **Firmware:** C *bare-metal* (`avr-gcc`) e C++ (Arduino/ESP8266 — `PubSubClient`, `WiFiManager`, `Adafruit_SSD1306`)
- **Backend & Visualização:** Eclipse Mosquitto (MQTT), Node-RED, Node.js, SQLite

---

## Como Configurar (Protótipo Atual)

1. **ATmega328P:** compilar e gravar [`firmware/atmega328p/atmega328.c`](firmware/atmega328p/atmega328.c) com `avr-gcc` / Microchip Studio (alvo `ATmega328P`, `F_CPU = 16000000UL`).
2. **ESP8266:** abrir [`firmware/esp8266/esp8266.cpp`](firmware/esp8266/esp8266.cpp), ajustar as credenciais padrão (`DEFAULT_SSID`, `DEFAULT_PASSWORD`, `DEFAULT_MQTT_SERVER`) ou configurar diretamente via portal cativo `ESP-Telemetry-Setup` (`192.168.4.1`).
3. **Base de Dados:** utilizar [`database/labsis_telemetry_seed.db`](database/labsis_telemetry_seed.db) (já inclui o catálogo de veículos) ou criar uma instância vazia com [`database/schema.sql`](database/schema.sql).
4. **Broker & Node-RED:** iniciar o **Mosquitto** (porta `1883`), abrir o **Node-RED** (`http://localhost:1880`), importar [`nodered/flows.json`](nodered/flows.json) e configurar o caminho da base de dados SQLite e os nós de notificação (Email/Telegram).

---

## Documentação

- [Especificação do Projeto — Telemetria Automóvel (PDF)](docs/Especificacao_Telemetria_Automovel.pdf)
- [Diagrama de Blocos (PDF)](docs/Diagrama_Blocos.pdf)

---

## Contexto Académico e Autores

- **Instituição:** Instituto Superior de Engenharia do Porto (ISEP)
- **Curso:** Licenciatura em Engenharia Eletrotécnica e de Computadores (LEEC)
- **Unidade Curricular:** Laboratório de Sistemas (LABSI) — 2026/2027
- **Equipa:** Marcel da Silva e Daniel Afonso
