# Monitoramento Remoto de Medidores Eletrônicos de Leite com IoT

### Retrofit IoT, Identificação Animal via RFID e Telemetria em Tempo Real para Pecuária Leiteira de Precisão

![Aquisição](https://img.shields.io/badge/Aquisi%C3%A7%C3%A3o-Arduino%20Uno%20(4%20Canais)-1F3A5F?style=flat-square)
![Conectividade](https://img.shields.io/badge/Gateway-NodeMCU%20ESP8266%20Wi--Fi-2B4C7E?style=flat-square)
![RFID](https://img.shields.io/badge/Identifica%C3%A7%C3%A3o-RFID%20MFRC522-2B4C7E?style=flat-square)
![Stack Web](https://img.shields.io/badge/Plataforma-Spring%20Boot%20%7C%20MySQL%20%7C%20React-334E68?style=flat-square)
![Validação](https://img.shields.io/badge/Status-Validado%20em%20Campo%20(MG)-1B6B52?style=flat-square)

---

Solução **AgriTech / IoT** completa desenvolvida para conectar medidores eletrônicos digitais de ordenha já existentes à nuvem, associando automaticamente o volume de leite produzido a cada animal do rebanho através de um **leitor RFID portátil sem fio**.

O projeto abrange desde a **caracterização elétrica dos sensores comerciais em osciloscópio** e o projeto de **dois subsistemas embarcados complementares** (Central de Medição de 4 canais + Leitor RFID Portátil com IHM local) até a integração com **API REST (Java Spring Boot + MySQL)** e **dashboard web em React.js**, com validação operacional em fazenda leiteira real no sul de Minas Gerais.

---

## Sumário

1. [Objetivo](#objetivo)
2. [Justificativa Técnica](#justificativa-técnica)
3. [Cenários de Uso](#cenários-de-uso)
4. [Arquitetura do Sistema](#arquitetura-do-sistema)
5. [Caracterização de Sinal e Retrofit dos Medidores](#caracterização-de-sinal-e-retrofit-dos-medidores)
6. [Central de Medição de Produção](#central-de-medição-de-produção)
7. [Leitor RFID Portátil Sem Fio](#leitor-rfid-portátil-sem-fio)
8. [Integração com API REST e Plataforma Web](#integração-com-api-rest-e-plataforma-web)
9. [Validação em Campo e Resultados Reais](#validação-em-campo-e-resultados-reais)
10. [Implantação e Estrutura do Repositório](#implantação-e-estrutura-do-repositório)
11. [Contato](#contato)
12. [Stack Técnica e Tecnologias Utilizadas](#stack-técnica-e-tecnologias-utilizadas)

---

## Objetivo

O objetivo deste projeto é projetar e validar em campo um **ecossistema IoT de baixo custo para pecuária leiteira de precisão**, capaz de integrar medidores eletrônicos digitais já existentes em salas de ordenha à nuvem e vincular automaticamente cada litro produzido à identidade individual do animal via **RFID**.

A solução visa substituir apontamentos manuais imprecisos por **telemetria individual em tempo real**, oferecendo ao produtor histórico estruturado, gráficos de produtividade e detecção precoce de anomalias sanitárias ou reprodutivas no rebanho.

---

## Justificativa Técnica

Embora muitas fazendas brasileiras já disponham de ordenha mecanizada com medidores eletrônicos digitais, a maioria desses equipamentos opera de forma isolada — sem conectividade de rede nem rastreabilidade por animal. Substituir toda a sala de ordenha por sistemas comerciais conectados representa um investimento proibitivo para pequenos e médios produtores.

O projeto soluciona esse cenário com engenharia aplicada ao campo:

- **Retrofit Não Invasivo Baseado em Caracterização Elétrica:** a análise em osciloscópio (`5 V → 0 V`) permitiu capturar diretamente os pulsos dos sensores já instalados via `Arduino Uno` (`5 V` nativo), preservando o funcionamento e o display originais dos medidores sem modificações destrutivas.
- **Divisão Funcional entre Aquisição (5 V) e Rede (Wi-Fi):** separar a leitura dos 4 canais e botões no `Arduino Uno` do gateway HTTP/SoftAP no `NodeMCU ESP8266` simplifica a interface elétrica com o ambiente de ordenha e isola falhas de Wi-Fi da contagem física.
- **Identificação Móvel na Sala de Ordenha:** o **leitor RFID portátil a bateria** (`ESP8266` + `MFRC522` + potenciômetro seletor `A0` + display I²C) adapta-se à rotina real do ordenhador sem exigir antenas fixas de alto custo em cada contenção.
- **Comissionamento Sem Código em Campo:** ambos os módulos Wi-Fi oferecem portal SoftAP embarcado com gravação em EEPROM, permitindo conectar o sistema à rede da propriedade pelo celular.

---

## Cenários de Uso

| Cenário na Propriedade Leiteira | Como a Solução Atua | Impacto Prático |
| :--- | :--- | :--- |
| **Controle Individual de Produtividade** | Vincula cada sessão de ordenha ao brinco/tag RFID do animal e registra pulsos volumétricos em tempo real no banco MySQL. | Ranqueamento preciso de matrizes, apoio a descarte seletivo e ajuste de nutrição por animal. |
| **Detecção Precoce de Doenças e Bem-Estar** | Curvas individuais na plataforma web evidenciam quedas abruptas de produção (como o caso validado de queda > 50% por inflamação no casco). | Intervenção veterinária antecipada, reduzindo perdas produtivas e custos de tratamento. |
| **Manejo Reprodutivo e Identificação de Cio** | Variações pontuais na curva diária sinalizam comportamento compatível com período de cio (validado em campo). | Inseminação artificial no momento ideal, elevando a taxa de concepção do rebanho. |
| **Gestão Remota da Fazenda** | Acompanhamento pelo painel web React/Netlify do status dos medidores, histórico filtrável e volume total ordenhado à distância. | Decisões operacionais baseadas em dados reais mesmo fora da sala de ordenha. |

---

## Arquitetura do Sistema

Medidores eletrônicos comerciais utilizados em salas de ordenha oferecem boa precisão volumétrica local, mas normalmente não dispõem de conectividade de rede nem de vínculo automatizado com a identidade individual de cada animal. A arquitetura desenvolvida resolve essa lacuna por meio de dois dispositivos embarcados independentes sincronizados com um servidor central:

```mermaid
flowchart TB
    subgraph SALA["Sala de Ordenha — Central de Medição (4 Canais)"]
        SENS["4x Medidores Eletrônicos (Sinal 5 V → 0 V) + 4x Botões de Encerramento"]
        UNO["Arduino Uno (Aquisição 5 V — D2..D9)"]
        GW["NodeMCU ESP8266 (Gateway Wi-Fi + Portal SoftAP)"]
        SENS --> UNO
        UNO -->|SoftwareSerial 38400 bps| GW
    end

    subgraph PORTATIL["Identificação Individual — Leitor RFID Portátil"]
        TAG["Tag RFID do Animal + Operador"]
        RFID["Leitor MFRC522 (SPI) + Seletor A0 + Botão D3 + Display I2C"]
        ESP_R["NodeMCU ESP8266 (Máquina de Estados + Wi-Fi)"]
        TAG --> RFID
        RFID --> ESP_R
    end

    subgraph CLOUD["Camada de Aplicação e Persistência"]
        API["Backend REST (Java Spring Boot)"]
        DB["Banco de Dados Relacional (MySQL)"]
        WEB["Plataforma Web React.js (Netlify)"]
        API <--> DB
        API <--> WEB
    end

    GW -->|HTTP GET: pulsar / encerrar| API
    ESP_R -->|HTTP GET: listar / buscarporuid / inserir| API
```

### Comparativo dos Módulos Embarcados

| Característica | Central de Medição | Leitor RFID Portátil Sem Fio |
| :--- | :--- | :--- |
| **Hardware** | `Arduino Uno` + `NodeMCU ESP8266` (`GND` comum) | `NodeMCU ESP8266 (LoLin V3)` + `MFRC522` + Display I²C + Potenciômetro `B50K` |
| **Função em Campo** | Capturar pulsos de 4 medidores em tempo real e encerrar sessões de ordenha | Selecionar medidor disponível, ler a tag RFID do animal e abrir a sessão vinculada |
| **Alimentação** | Fonte dedicada na sala de ordenha (`5 V`) | Operação portátil a bateria com chave liga/desliga |
| **Interface Local** | 4 botões de encerramento (`D6`–`D9`) + LED heartbeat (`1 s`) | Display I²C, potenciômetro seletor (`A0`) e botão de confirmação (`D3`) |
| **Provisionamento Wi-Fi** | Portal web embarcado SoftAP (`ESP8266WebServer` :80) + `EEPROM` | Portal web embarcado SoftAP (`ESP8266WebServer` :80) + `EEPROM` |

---

## Caracterização de Sinal e Retrofit dos Medidores

Antes da definição do hardware de aquisição, foi realizada a **caracterização elétrica em laboratório com osciloscópio** diretamente nos sensores dos medidores eletrônicos comerciais:

- **Nível de Repouso:** `5 V DC` contínuos na saída do sensor.
- **Evento de Detecção:** transição para **`0 V` (lógica ativa baixa)** sempre que o sensor detecta a passagem/medida de volume de leite.

Essa caracterização permitiu implementar um **retrofit não invasivo**: o sinal de `5 V → 0 V` é lido diretamente pelas entradas digitais do **Arduino Uno** configuradas em `INPUT_PULLUP`, preservando integralmente o funcionamento original e o display digital dos medidores já instalados na fazenda.

---

## Central de Medição de Produção

A Central separa a **leitura elétrica em lógica 5 V** (Arduino Uno) da **conectividade Wi-Fi e requisições HTTP** (NodeMCU ESP8266), garantindo compatibilidade direta com os sensores dos medidores sem sobrecarregar o microcontrolador de rede.

<p align="center">
  <img src="./Circuito_Central.png" alt="Diagrama de interligação da Central de Medição (Arduino Uno e NodeMCU ESP8266)" width="760">
  <br>
  <em>Interligação da Central de Medição: 4 canais de medidores (D2–D5), 4 botões de encerramento (D6–D9), barramento SoftwareSerial entre Arduino Uno (D11/D12) e NodeMCU (D1/D0) com referência GND compartilhada.</em>
</p>

### Mapeamento de Pinos da Central

| Controlador | Pino(s) | Modo / Interface | Função |
| :--- | :--- | :--- | :--- |
| **Arduino Uno** | `D2`, `D3`, `D4`, `D5` | `INPUT_PULLUP` | Entradas de sinal dos **Medidores 1 a 4** (ativo em `0 V`, janela `INTERVALO_PULSO = 500 ms`) |
| **Arduino Uno** | `D6`, `D7`, `D8`, `D9` | `INPUT_PULLUP` | Botões de **encerramento de ordenha** dos canais 1 a 4 (debounce de `3000 ms`) |
| **Arduino Uno** | `D11` (RX) / `D12` (TX) | `SoftwareSerial` (`38400 bps`) | Comunicação serial com o NodeMCU |
| **NodeMCU ESP8266** | `D1` (RX) / `D0` (TX) | `SoftwareSerial` (`38400 bps`) | Recepção dos quadros de pulso e encerramento enviados pelo Arduino |
| **Ambos** | `GND` ↔ `GND` | Referência comum | Equalização de potencial entre aquisição e gateway |

### Protocolo Serial Interno (`Arduino → NodeMCU`)

O Arduino codifica cada evento físico em um quadro compacto delimitado por `@`, `$` e `#`, transmitido a `38400 bps`:

| Quadro Serial | Código (`tipo`) | Canal (`1..4`) | Ação Executada pelo NodeMCU |
| :--- | :---: | :---: | :--- |
| `@1$<canal>#` | `1` | `1` a `4` | Chama `pulsar(canal)` — registra incremento de volume na sessão ativa do medidor |
| `@2$<canal>#` | `2` | `1` a `4` | Chama `encerrar(canal)` — finaliza a sessão de ordenha do animal atual no medidor |

---

## Leitor RFID Portátil Sem Fio

O leitor portátil permite que o operador, diretamente na sala de ordenha, selecione o medidor livre, leia a tag RFID do animal e inicie a sessão de ordenha vinculada na nuvem antes da coleta.

<p align="center">
  <img src="./Leitor%20RFID%20sem%20fio.png" alt="Esquemático completo do Leitor RFID Portátil Sem Fio com NodeMCU ESP8266" width="780">
  <br>
  <em>Esquemático do Leitor RFID portátil: NodeMCU ESP8266, módulo RFID MFRC522 (SPI), display I²C, potenciômetro seletor B50K (A0), botão de confirmação (D3) e alimentação a bateria.</em>
</p>

### Mapeamento de Pinos do Leitor Portátil (`Leitor_RFID_Portatil_Esp8266.ino`)

| Periférico | Interface | Pinos no NodeMCU ESP8266 | Função |
| :--- | :--- | :--- | :--- |
| **Leitor RFID `MFRC522`** | SPI | `D8` (`SS`), `D0` (`RST`), `D5` (`SCK`), `D6` (`MISO`), `D7` (`MOSI`) | Leitura do UID das tags RFID dos animais |
| **Display I²C** | I²C | `D1` (`SCL`), `D2` (`SDA`) | Feedback operacional (status Wi-Fi, medidor selecionado, nome do animal e alertas) |
| **Potenciômetro `B50K`** | Analógico | `A0` (`seletor`) | Navegação intuitiva pela lista de medidores (`mapearValorParaMedidor()`) |
| **Botão de Ação** | Digital | `D3` (`botao`, `INPUT_PULLUP`) | Início do fluxo, seleção de medidor e confirmação da sessão |

> [!NOTE]
> **Compatibilidade de Display I²C:** o firmware de referência [`Leitor_RFID_Portatil_Esp8266.ino`](./Leitor_RFID_Portatil_Esp8266.ino) controla um display `LCD 20×4 I²C` (endereço `0x27` via `LiquidCrystal_I2C`), enquanto o diagrama de montagem ilustra a variante com display `OLED SSD1306 I²C` — ambos utilizando os mesmos pinos físicos `D1 (SCL)` e `D2 (SDA)`.

### Fluxo Operacional do Leitor (Máquina de Estados)

```mermaid
stateDiagram-v2
    [*] --> OCIOSO: Boot + Conexão Wi-Fi + MFRC522 Init

    OCIOSO --> OCIOSO: Leitura avulsa de Tag (exibe UID por 5 s)
    OCIOSO --> SELECAO_MEDIDOR: Botão D3 pressionado (GET listartodos)

    SELECAO_MEDIDOR --> SELECAO_MEDIDOR: Gira potenciômetro A0 ou medidor ocupado
    SELECAO_MEDIDOR --> LEITURA_RFID: Botão D3 em medidor livre

    LEITURA_RFID --> CONFIRMACAO: Tag válida e animal livre (GET buscarporuid)
    LEITURA_RFID --> OCIOSO: Animal ocupado ou tag não cadastrada

    CONFIRMACAO --> OCIOSO: Botão D3 confirmado (GET inserir sessão)

    SELECAO_MEDIDOR --> OCIOSO: Timeout de inatividade (30 s)
    LEITURA_RFID --> OCIOSO: Timeout de inatividade (30 s)
```

---

## Integração com API REST e Plataforma Web

### Endpoints REST Consumidos pelos Firmwares

| Origem | Método | Rota | Finalidade |
| :--- | :---: | :--- | :--- |
| **Leitor RFID** | `GET` | `/v1/medidores/listartodos` | Retorna array JSON (`id_medidor`, `descricao`, `status`) para seleção local em campo |
| **Leitor RFID** | `GET` | `/v1/animais/platform/buscarporuid/{uid}` | Valida a tag RFID lida e retorna `idanimal`, `nome`, `uid` e `status` de ocupação |
| **Leitor RFID** | `GET` | `/v1/sessoes/platform/inserir/{id_medidor}/{id_animal}` | Associa o animal ao medidor selecionado e abre uma nova sessão de ordenha |
| **Central (NodeMCU)** | `GET` | `/v1/sessoes/platfomr/pulsar/{canal}` | Registra incremento volumétrico na sessão ativa correspondente ao medidor (`1..4`) |
| **Central (NodeMCU)** | `GET` | `/v1/sessoes/platfomr/encerrar/{canal}` | Encerra a sessão de ordenha ativa no medidor indicado |

### Comissionamento Wi-Fi e Stack da Plataforma Web

- **Portal SoftAP Embarcado (ambos os ESP8266):** ao inicializar, cada NodeMCU expõe um servidor HTTP na porta `80` (`/`, `/action_new_connection`, `/action_previous_connection`) com varredura de redes Wi-Fi disponíveis e gravação persistente de SSID/senha em `EEPROM` (`98 bytes`), permitindo trocar a rede da fazenda sem recompilar o firmware.
- **Aplicação Web (`React.js` + `Java Spring Boot` + `MySQL`, hospedagem `Netlify`):**
  1. **Painel de Medidores em Tempo Real:** indicação instantânea de medidores ativos/inativos na sala de ordenha.
  2. **Gestão de Rebanho e Tags RFID:** cadastro e vinculação entre brinco visual e UID RFID de cada animal.
  3. **Histórico de Ordenhas:** consulta detalhada e filtrável das sessões registradas.
  4. **Análise Gráfica Individual:** curvas históricas de pesagem por animal para detecção visual rápida de desvios de produtividade.

---

## Validação em Campo e Resultados Reais

O sistema completo foi implantado e validado em **ambiente real de produção** em uma fazenda leiteira com ordenha mecanizada localizada em **Jesuânia (MG)** durante o mês de novembro, demonstrando a integração prática entre retrofit de hardware, identificação RFID e análise de dados em nuvem.

### Piloto Inicial — Animais Monitorados (~2.000 Litros Registrados no Mês)

| Animal | Brinco de Identificação | Tag RFID Associada |
| :---: | :---: | :--- |
| 1 | `506` | `12047841169` |
| 2 | `614` | `74512134785` |
| 3 | `1474` | `447952123545` |

### Detecção Precoce de Anomalias Comprovada em Campo

| Data | Animal (Brinco) | Anomalia Detectada pela Telemetria | Diagnóstico e Ação Tomada |
| :---: | :---: | :--- | :--- |
| **16/nov** | `1474` | Queda abrupta superior a **50%** na produção diária habitual | Avaliação veterinária identificou **inflamação no casco**, viabilizando tratamento preventivo imediato e preservação do bem-estar animal. |
| **19/nov** | `614` | Redução súbita e atípica no volume ordenhado | Diagnóstico de **período de cio**, permitindo a realização oportuna de **inseminação artificial** e ganho direto na eficiência reprodutiva. |

---

## Implantação e Estrutura do Repositório

### Roteiro Resumido de Gravação

1. **Central de Medição:** monte as interligações conforme [`Circuito_Central.png`](./Circuito_Central.png) (e o guia auxiliar [`Central para conexão dos Medidores.docx`](./Central%20para%20conex%C3%A3o%20dos%20Medidores.docx)), grave [`Central_Medicao_Arduino.ino`](./Central_Medicao_Arduino.ino) no **Arduino Uno** e [`Central_Medicao_Nodemcu.ino`](./Central_Medicao_Nodemcu.ino) no **NodeMCU ESP8266** (ajustando `BASE_URL` para o endereço do seu servidor).
2. **Leitor RFID Portátil:** monte o circuito conforme [`Leitor RFID sem fio.png`](./Leitor%20RFID%20sem%20fio.png), mantenha [`Medidor.h`](./Medidor.h) na mesma pasta de [`Leitor_RFID_Portatil_Esp8266.ino`](./Leitor_RFID_Portatil_Esp8266.ino) e faça o upload no **NodeMCU ESP8266** (bibliotecas: `MFRC522`, `LiquidCrystal_I2C`, `ArduinoJson`, `ESP8266WiFi`, `ESP8266WebServer`, `ESP8266HTTPClient`).
3. **Configuração Wi-Fi em Campo:** conecte-se ao SoftAP de cada módulo ESP8266, acesse o IP do portal na porta `80` e salve as credenciais da rede local da fazenda na EEPROM.

### Arquivos do Repositório

| Arquivo | Descrição |
| :--- | :--- |
| [`Central_Medicao_Arduino.ino`](./Central_Medicao_Arduino.ino) | Firmware do Arduino Uno: captura de pulsos dos 4 medidores, botões de encerramento e protocolo serial `@1$`/`@2$` |
| [`Central_Medicao_Nodemcu.ino`](./Central_Medicao_Nodemcu.ino) | Firmware do NodeMCU Central: parser serial, cliente HTTP REST (`pulsar`/`encerrar`) e portal Wi-Fi SoftAP/EEPROM |
| [`Leitor_RFID_Portatil_Esp8266.ino`](./Leitor_RFID_Portatil_Esp8266.ino) | Firmware do leitor portátil: leitura RFID `MFRC522`, seleção por potenciômetro `A0`, LCD I²C e abertura de sessões via API |
| [`Medidor.h`](./Medidor.h) | Classe de domínio `Medidor` (`id`, `descricao`, `status_medidor`) usada pelo leitor portátil |
| [`Circuito_Central.png`](./Circuito_Central.png) | Diagrama elétrico de interligação da Central de Medição |
| [`Leitor RFID sem fio.png`](./Leitor%20RFID%20sem%20fio.png) | Diagrama esquemático completo do Leitor RFID Portátil |
| [`Central para conexão dos Medidores.docx`](./Central%20para%20conex%C3%A3o%20dos%20Medidores.docx) | Guia ilustrado de montagem e gravação da Central de Medição |
| [`README.md`](./README.md) | Documentação técnica completa do sistema |

---

## Contato

- **Autor:** Aislan Silva Costa — Sistemas Embarcados, IoT e Automação Aplicada
- **E-mail:** [comprasaislan@gmail.com](mailto:comprasaislan@gmail.com)
- **LinkedIn:** [linkedin.com/in/aislan-silva-costa-660814341](https://www.linkedin.com/in/aislan-silva-costa-660814341/)

---

## Stack Técnica e Tecnologias Utilizadas

| Categoria | Itens |
| :--- | :--- |
| **Hardware** | `Arduino Uno (ATmega328P)` `NodeMCU ESP8266` `Leitor RFID MFRC522` `Display LCD 20x4 I2C` `Display OLED I2C` `Potenciômetro B50K` `Medidores Eletrônicos de Leite` |
| **Protocolos** | `HTTP/1.1 (REST)` `JSON` `SPI` `I2C` `UART (SoftwareSerial 38400 bps)` `RFID 13,56 MHz` |
| **Tecnologias** | `C++` `Arduino Framework` `Wi-Fi` `WebServer (SoftAP)` `EEPROM` `ArduinoJson` `React.js` `Java Spring Boot` `MySQL` `Netlify` `AgriTech / IoT` `Engenharia Reversa (Osciloscópio)` |
