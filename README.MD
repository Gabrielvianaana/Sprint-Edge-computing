# 🏀 Passa a Bola – Integração ESP32 + FIWARE

Este projeto simula a leitura de um cartão (UID) por um ESP32 e exibe as informações de uma jogadora cadastrada no **FIWARE Orion Context Broker**, utilizando um **display LCD I2C 16x2**. O botão físico funciona como gatilho para a leitura.

## ⚙️ Funcionalidades
- Conexão do ESP32 ao Wi-Fi.
- Exibição de mensagens no **LCD I2C 16x2**.
- Botão para simular leitura de cartão (UID).
- Consulta ao **FIWARE Orion Context Broker** via API REST.
- Parse da resposta JSON usando **ArduinoJson**.
- Exibição do nome da jogadora retornado pelo FIWARE no LCD.

---

## 🖼️ Esquema de Hardware
- **ESP32 DevKit V1**
- **LCD I2C 16x2** (endereço padrão `0x27`)
- **Botão** ligado ao pino `GPIO 12` com `INPUT_PULLUP`

### Ligações do LCD
| LCD Pin | ESP32 Pin |
|---------|-----------|
| VCC     | 3.3V      |
| GND     | GND       |
| SDA     | GPIO 21   |
| SCL     | GPIO 22   |

### Botão
- Um terminal → **GPIO12**  
- Outro terminal → **GND**

---

## 📦 Dependências

Adicione no seu `libraries.txt` (Wokwi) ou instale via Arduino IDE:

- **WiFi.h** (já incluso no core ESP32)
- **HTTPClient.h** (já incluso no core ESP32)
- **Wire.h** (I2C)
- **LiquidCrystal_I2C**
- **ArduinoJson**

No Wokwi, use:




---

## ▶️ Como executar no Wokwi
1. Clone este repositório ou copie os arquivos.  
2. Abra no [wokwi.com](https://wokwi.com).  
3. Configure o `libraries.txt` com as dependências.  
4. Clique em **Start Simulation**.  
5. Pressione o botão **SCAN** → o ESP32 faz a requisição ao Orion e mostra no LCD.

---

## 🌐 Integração com FIWARE

O ESP32 consulta diretamente a entidade de uma jogadora no **Orion Context Broker**:

- **URL base configurada no código:**

- **Entidade alvo:**

- **Headers usados:**
```http
Fiware-Service: fantasy
Fiware-ServicePath: /

Exmplo de identidade Orion
{
  "id": "Player_01",
  "type": "Player",
  "name": {
    "type": "Text",
    "value": "Marta"
  }
}

Fluxo

1. O botão é pressionado → UID simulado é lido (01).

2. ESP32 faz GET http://<orion>:1026/v2/entities/Player_01.

3. Orion retorna o JSON da jogadora.

4. O ESP32 parseia o JSON e mostra no LCD:

Jogadora:
Marta

📂 Estrutura do Código

setup() → inicializa LCD, botão, conecta ao Wi-Fi.

loop() → monitora o botão e dispara a função de consulta.

consultarFIWARE(uid) → faz a chamada REST ao Orion, parseia JSON e exibe os dados no LCD.

🚀 Próximos Passos

Conectar com IoT Agent + Orion via MQTT em vez de REST.

Salvar histórico no STH-Comet/QuantumLeap.

Expandir atributos (pontuação, posição, equipe etc).

Integrar com dashboard de estatísticas.