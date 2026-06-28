# `sprint1-iot-forzy: Sistema Anti-Incendio IoT com ESP32`

> Sprint 1 Forzy · IoT: firmware ESP32 para monitoramento de incendio com potenciometro, servo, LEDs e buzzer. MQTT sobre TLS para HiveMQ, automacao n8n, dashboard HTML local. FIAP 2026.

---

## `Tecnologias`

![C++](https://img.shields.io/badge/C%2B%2B-Arduino-blue)
![ESP32](https://img.shields.io/badge/ESP32-WiFi%20%2B%20MQTT-red)
![MQTT TLS](https://img.shields.io/badge/MQTT-TLS%208883-green)
![HiveMQ](https://img.shields.io/badge/HiveMQ-Cloud-orange)
![n8n](https://img.shields.io/badge/n8n-automacao-pink)
![License](https://img.shields.io/badge/license-MIT-green)

---

## `O que faz`

Sistema embarcado de monitoramento e controle de incendio:

- **Sensor**: potenciometro simula nivel de fumaca/temperatura (0-100%)
- **Limiar configuravel**: `#define LIMIAR 70` (dispara alerta acima de 70%)
- **Atuadores**: servo (valvula), LED verde/vermelho/azul, buzzer
- **Estados**: LIVRE → ATENCAO → PERIGO → CRITICO com resposta proporcional
- **MQTT TLS**: telemetria publicada a cada ciclo, alertas em topico separado
- **Automacao**: n8n workflow consome MQTT e dispara notificacoes

---

## `Arquitetura`

```
ESP32
    |-- Potenciometro (GPIO 34)  → nivel de risco 0-100%
    |-- Servo Motor (GPIO 18)    → valvula: fecha ao detectar perigo
    |-- Relay (GPIO 26)          → aciona sistema de supressao
    |-- LED Verde (GPIO 2)       → estado LIVRE
    |-- LED Vermelho (GPIO 4)    → estado PERIGO/CRITICO
    |-- LED Azul (GPIO 13)       → estado ATENCAO
    |-- Buzzer (GPIO 14)         → alarme sonoro
    |
    WiFi → MQTT TLS (HiveMQ Cloud :8883)
        topics:
            fiap/iot/incendio/TAG-SETOR-B01/telemetria
            fiap/iot/incendio/TAG-SETOR-B01/alerta
    |
    n8n workflow → notificacoes externas
```

---

## `Credenciais`

As credenciais WiFi e MQTT estao em `secrets.h` (gitignoreado). Copie o template:

```bash
cp secrets.h.example secrets.h
# Edite com suas credenciais HiveMQ Cloud e WiFi
```

---

## `Payload MQTT`

```json
{
  "tag": "TAG-SETOR-B01",
  "nivel": 75,
  "estado": "PERIGO",
  "servo_angulo": 90,
  "timestamp": 12345678
}
```

---

## `Evolucao IoT Forzy`

| Sprint | Repo | Avanco |
|--------|------|--------|
| Sprint 1 (este) | `sprint1-iot-forzy` | Sensor local + MQTT + n8n |
| Sprint 2 | `sprint2-iot-forzy` | + Supabase + Telegram + Grafana |
| GS 2026.1 | `iot-space-launch-monitor` | Versao final integrada com IoT espacial |

---

## `Licenca`

Distribuido sob a licenca MIT.

---

## `Autor`

**Arthur Baptista dos Santos**
RM 565346 · Inteligencia Artificial · FIAP 2025-2026

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Arthur%20Baptista-0077B5?logo=linkedin)](https://linkedin.com/in/arthur-baptista-dos-santos)
[![GitHub](https://img.shields.io/badge/GitHub-Arthur--Baptista--dos--Santos-181717?logo=github)](https://github.com/Arthur-Baptista-dos-Santos)
