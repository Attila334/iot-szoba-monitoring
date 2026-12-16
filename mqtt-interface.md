# MQTT interfész dokumentáció

## 1. Topicok

A projekt két alkalmazási MQTT topicot használ.

| Topic | Irány | Jelentés | Javasolt QoS |
|---|---|---|---:|
| `nyiregyhaza/iot_csapat/room01/telemetry` | ESP32 → MQTT broker → Node-RED → ThingsBoard | Mért adatok és eszközállapot | 1 |
| `nyiregyhaza/iot_csapat/room01/command` | ThingsBoard → Node-RED → MQTT broker → ESP32 | Relék vezérlése | 1 |

A QoS 1 „legalább egyszeri” kézbesítést biztosít, ezért ugyanaz az üzenet ismételten is megérkezhet. A fogadó oldalon célszerű idempotens feldolgozást alkalmazni. A tényleges QoS-értékeket az ESP32 firmware-ben és a Node-RED MQTT node-okban egyezően kell beállítani.

## 2. Normál telemetria – példa

```json
{
  "device_id": "esp32-room01",
  "temperature_c": 24.6,
  "humidity_pct": 48.2,
  "relay1": false,
  "relay2": true,
  "status": "OK"
}
```

## 3. Hibaállapot – példa

```json
{
  "device_id": "esp32-room01",
  "temperature_c": null,
  "humidity_pct": null,
  "relay1": false,
  "relay2": false,
  "status": "ERROR",
  "error": "DHT11_READ_FAILED"
}
```

A `null` érték azt jelzi, hogy az adott mérés nem áll rendelkezésre; hibás mérés esetén ne küldjön a rendszer megtévesztő, korábban mért adatot friss mérésként.

## 4. Vezérlési parancs – példa

```json
{
  "relay1": true,
  "relay2": false
}
```

- `true`: a relé bekapcsolási parancsa.
- `false`: a relé kikapcsolási parancsa.

A relémodul lehet aktív LOW logikájú, ezért a JSON-ban szereplő logikai állapot és a GPIO fizikai szintje nem feltétlenül azonos. A firmware-nek ezt kezelnie kell.

## 5. Üzenetkezelési követelmények

- Az ESP32 feliratkozik a `.../command` topicra.
- Az ESP32 a mért adatokat a `.../telemetry` topicra publikálja.
- A Node-RED validálja a beérkező JSON-t, majd továbbítja a telemetriát a ThingsBoard felé.
- A dashboardról érkező parancsokat a Node-RED alakítja át a firmware által elvárt JSON-formátumra.
- Hibás JSON, ismeretlen mező vagy érvénytelen adattípus esetén a parancsot el kell utasítani.
- Ne tegyél közzé Wi-Fi-jelszót, MQTT-hitelesítő adatot vagy ThingsBoard tokent a repositoryban.
- Nyilvános MQTT broker esetén a topicnév önmagában nem hozzáférés-védelem. Valós eszközvezérléshez hitelesített, titkosított broker és jogosultságkezelés javasolt.
