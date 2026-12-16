# ESP32-alapú IoT szobamonitoring és vezérlőrendszer

> **Projektverzió:** 1.0.0  
> **Állapot:** Karbantartott és egységesített dokumentáció

## 1. A projekt célja

A projekt egy ESP32 mikrokontrollerre épülő IoT-rendszer, amely DHT11 érzékelővel hőmérsékletet és páratartalmat mér, az adatokat MQTT-n keresztül továbbítja, 0,96 hüvelykes OLED kijelzőn helyben megjeleníti, továbbá két relékimenetet biztosít. A relék automata üzemmódban a hőmérsékletküszöb (`23,0 °C`) alapján, manuális módban pedig a Node-RED / ThingsBoard felületéről küldött parancsokkal vezérelhetők.

## 2. Rendszerfelépítés

* **Mikrokontroller:** ESP32 Dev Module
* **Érzékelő:** DHT11 hőmérséklet- és páratartalom-mérő (`GPIO 4`)
* **Kimenetek:** Kétcsatornás, aktív-LOW relémodul — 1. relé / Hűtés (`GPIO 18`), 2. relé / Világítás (`GPIO 19`), státusz LED (`GPIO 2`)
* **Kezelőszervek:** Külső nyomógomb (`GPIO 15`) és beépített BOOT gomb (`GPIO 0`) az OLED oldalak léptetéséhez
* **Kijelző:** 0,96" 128×64 I²C OLED (`SDA: GPIO 21`, `SCL: GPIO 22`, cím: `0x3C` / `0x3D`)
* **Üzenetközvetítés:** MQTT (`broker.hivemq.com:1883` vagy helyi Mosquitto broker)
* **Feldolgozás és integráció:** Node-RED (`node-red/flows.json`)
* **Dashboard és vezérlés:** ThingsBoard / Node-RED Dashboard 2.0
* **Konténerkörnyezet:** Docker Compose (`docker/compose.yaml`)

Részletes architektúra és diagramok:
* [`docs/architecture/architecture.md`](docs/architecture/architecture.md)
* [`Architektúra/DockerArchitektúúra.jpg`](Architektúra/DockerArchitektúúra.jpg)

## 3. Adatáramlás és kommunikáció

Az ESP32 2 másodpercenként publikálja a mért adatokat, és folyamatosan figyeli a vezérlő parancsokat:

| Cél | Alapértelmezett csapat topic | Irány |
| :--- | :--- | :--- |
| **Telemetria** | `nyiregyhaza/iot_csapat/room01/telemetry` | ESP32 → MQTT Broker → Node-RED → ThingsBoard |
| **Vezérlés** | `nyiregyhaza/iot_csapat/room01/command` | ThingsBoard / Node-RED → MQTT Broker → ESP32 |

> **Megjegyzés:** A Node-RED flow importálása után ellenőrizd az `mqtt in` és `mqtt out` csomópontok topic-beállításait, hogy pontosan egyezzenek a `firmware/src/secrets.h` fájlban megadott értékekkel. Részletes üzenetformátumok: [`mqtt-interface.md`](mqtt-interface.md).

## 4. Hardver és firmware telepítése

A bekötési rajz a [`Architektúra/Kapcsolási rajz.jpg`](Architektúra/Kapcsolási%20rajz.jpg) fájlban, a részletes GPIO-kiosztás és érintésvédelmi előírások a [`hardware.md`](hardware.md) dokumentumban találhatók.

### Szükséges Arduino könyvtárak
* `Adafruit SSD1306`
* `Adafruit GFX Library`
* `DHT sensor library` (Adafruit)
* `PubSubClient`

### Firmware feltöltése
1. Másold le a tiszta sablonfájlt (`firmware/include/secrets.h.example`) `firmware/src/secrets.h` néven. *(Ne használj olyan sablont, amely valós Wi-Fi adatokat tartalmaz, és soha ne töltsd fel a `secrets.h` fájlt GitHubra!)*
2. Töltsd ki a saját `WIFI_SSID`, `WIFI_PASSWORD`, valamint az MQTT broker és topic adatokat.
3. Nyisd meg a `firmware/src/homerseklet.ino` fájlt Arduino IDE-ben (vagy PlatformIO-ban), válaszd ki az **ESP32 Dev Module** panelt, és töltsd fel a programot.

## 5. Szerveroldali környezet indítása (Docker)

1. Telepítsd a Docker Desktopot (Windows 11 esetén engedélyezett WSL 2 háttérrel).
2. Lépj be a `docker/` könyvtárba, és indítsd el a szolgáltatásokat:

   ```bash
   cd docker
   docker compose up -d
   ```

3. Ellenőrizd a futó konténereket:

   ```bash
   docker compose ps
   ```

4. Importáld a `node-red/flows.json` fájlt a Node-RED felületén (`http://localhost:1880`), és állítsd be a ThingsBoard eszköz tokenjét a HTTP Request csomópontban.

## 6. OLED kijelző és felhasználói kezelés

A kijelzőn a `GPIO 15` (vagy a `BOOT`) gomb megnyomásával 5 oldal között lehet lapozni (részletek: [`user-guide.md`](user-guide.md)):

| Oldal | Megnevezés | Tartalom |
| :---: | :--- | :--- |
| **1/5** | Főképernyő | NTP pontos idő és dátum, hőmérséklet, páratartalom, üzemmód (`AUTO` / `MAN`) |
| **2/5** | Klíma adatok | Részletes hőmérséklet és páratartalom, riasztási állapot (`>23,0 °C` vagy szenzorhiba) |
| **3/5** | Hőérzet & Komfort | Számított hőérzet (`Heat Index`) és komfortszint-besorolás |
| **4/5** | Vezérlés | Az 1. relé (Hűtés) és 2. relé (Lámpa) aktuális `BE` / `KI` állapota |
| **5/5** | Hálózati adatok | Wi-Fi kapcsolat állapota, IP-cím, jelerősség (RSSI), MQTT kapcsolat és üzemidő |

## 7. Tesztelés és biztonság

* **Tesztjegyzőkönyv:** [`docs/testing/test-protocol.md`](docs/testing/test-protocol.md)
* **Biztonsági dokumentáció:** [`docs/security/security.md`](docs/security/security.md)
* **Képernyőképek:** A működő rendszerről készült felvételek a `demo/screenshots/` mappában találhatók.

## 8. Készítők

| Név | Neptun-kód | GitHub-felhasználónév | Felelősségi kör |
| :--- | :--- | :--- | :--- |
| Bakk Bence | `R0X2KR` | `BakkBence` | Architektúra- és bekötési diagramok, hardver/MQTT dokumentáció, felhasználói útmutató, fő README |
| Kiss Dávid | `EDG24O` | `Hunty1` | ESP32 firmware fejlesztés, szenzor- és OLED-integráció |
| Demeter Attila | `JY133Z` | `Attila334` | Docker környezet, Node-RED flow és ThingsBoard integráció |