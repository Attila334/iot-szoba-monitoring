# Rendszerarchitektúra

## 1. Magas szintű blokkdiagram

Az alábbi Mermaid diagram szemlélteti a fizikai eszközök, az MQTT broker és az alkalmazási réteg közötti kapcsolatot, valamint az adat- és vezérlési útvonalakat.

```mermaid
flowchart LR
    subgraph Hardware["IoT Endpoint (ESP32)"]
        S[Szenzorok] -->|Mérés| MCU[ESP32 Mikrokontroller]
        MCU -->|Vezérlés| A[Aktuátorok]
    end

    subgraph Broker["MQTT Broker (HiveMQ)"]
        B((broker.hivemq.com:1883))
    end

    subgraph App["Edge / Dashboard"]
        UI[Kliens / Dashboard / Automatizáció]
    end

    MCU -- "Publish: .../telemetry" --> B
    B -- "Subscribe: .../telemetry" --> UI
    UI -- "Publish: .../command" --> B
    B -- "Subscribe: .../command" --> MCU
