# ESP32 Firmware

## Szükséges könyvtárak (Arduino IDE Library Manager)
- Adafruit SSD1306
- Adafruit GFX Library
- DHT sensor library (Adafruit)
- PubSubClient

## Telepítés és feltöltés
1. Másold le a `src/secrets.h.example` fájlt `src/secrets.h` néven.
2. Írd be a saját Wi-Fi hálózatod nevét (`WIFI_SSID`) és jelszavát (`WIFI_PASSWORD`).
3. Válaszd ki az `ESP32 Dev Module` panelt az Arduino IDE-ben, majd töltsd fel a kódot.