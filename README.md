# ESP32-alapú IoT szobamonitoring és vezérlőrendszer

> **Projektverzió:** 1.0.0  
> **Állapot:** Kész, véglegesített projekt és dokumentáció

## 1. A projekt célja

A projekt egy ESP32 mikrokontrollerre épülő IoT-rendszer, amely DHT11 érzékelővel hőmérsékletet és páratartalmat mér, az adatokat MQTT-n keresztül továbbítja, 0,96 hüvelykes OLED kijelzőn helyben megjeleníti, továbbá két relékimenetet biztosít. A relék a helyi nyomógombról, valamint a Node-RED Dashboard 2.0 és ThingsBoard felületekről küldött parancsok alapján vezérelhetők.

## 2. Rendszerfelépítés

- **Eszköz:** ESP32 DevKit (`firmware/src/homerseklet.ino`)
- **Érzékelő:** DHT11 (GPIO 4)
- **Kimenetek:** Kétcsatornás relémodul (GPIO 18 és GPIO 19)
- **Kezelőszerv:** Nyomógomb (GPIO 15)
- **Kijelző:** 0,96 hüvelykes I²C SSD1306 OLED (SDA: GPIO 21, SCL: GPIO 22)
- **Üzenetközvetítés:** MQTT (`broker.hivemq.com` és lokális Eclipse Mosquitto)
- **Feldolgozás és integráció:** Node-RED + Dashboard 2.0 (`node-red/flows.json`)
- **Dashboard és vezérlés:** ThingsBoard (`cloud/setup/dashboard.json`)
- **Fejlesztési/konténerkörnyezet:** Windows 11 és Docker Compose (`docker/compose.yaml`)

A részletes rendszerábra: [`docs/architecture/system-architecture.png`](docs/architecture/system-architecture.png). A szerkeszthető Draw.io forrás: [`docs/architecture/system-architecture.drawio`](docs/architecture/system-architecture.drawio).

## 3. Adatáramlás és kommunikáció

Az ESP32 a mért adatokat JSON formátumban a következő telemetriai topicra publikálja:

`iot_esp32/szenzor/adatok`

A vezérlési parancsok topicja:

`iot_esp32/vezerles`

A Node-RED feladata az MQTT-üzenetek fogadása, feldolgozása, a helyi Dashboard 2.0 felület frissítése, valamint az adatok HTTP POST kéréssel történő továbbítása a ThingsBoard felé. Részletek: [`docs/mqtt-interface.md`](docs/mqtt-interface.md).

## 4. Hardver és bekötés

A fizikai prototípus fotója a [`docs/images/prototipus.jpg`](docs/images/prototipus.jpg), a bekötési rajz pedig a [`docs/images/hardware-wiring.png`](docs/images/hardware-wiring.png) fájlban érhető el. Az alkatrészjegyzék, a GPIO-kiosztás és a biztonsági megfontolások a [`docs/hardware.md`](docs/hardware.md) fájlban találhatók.

**Fontos:** a relémodul tápfeszültségét és aktív logikai szintjét a konkrét modul adatlapja alapján kell ellenőrizni. Hálózati feszültségű fogyasztó bekötését csak megfelelő szaktudással, leválasztással és érintésvédelmi kialakítással szabad elvégezni.

## 5. Telepítés és indítás

### Háttérszolgáltatások (Docker)
1. Windows 11 alatt telepítsd a Docker Desktopot, és engedélyezd a szükséges virtualizációs/WSL 2 funkciókat.
2. Másold le a gyökérkönyvtárban található `.env.example` fájlt `.env` néven, és szükség esetén módosítsd a portokat.
3. Indítsd el a szolgáltatásokat a projekt gyökérkönyvtárából:

   ```bash
   docker compose -f docker/compose.yaml up -d

   ## 6. Felhasználói útmutató

A helyi OLED-kezelést (az 5 kijelzőoldal tartalmát és a gomb működését), valamint a Node-RED és ThingsBoard dashboardok használatát a [`docs/user-guide.md`](docs/user-guide.md) írja le.

## 7. Tesztelés és képernyőképek

A tesztelési ellenőrzőlista a [`demo/tests/test-checklist.md`](demo/tests/test-checklist.md) fájlban érhető el. A működő Node-RED és ThingsBoard felületekről készült képernyőképek a `demo/screenshots/` mappában találhatók:

- `nodered-flow.png`
- `thingsboard-dashboard.png`
- `thingsboard-telemetry.png`

## 8. Készítők és felelősségi körök

| Név | Neptun-kód | GitHub-felhasználónév | Felelősségi kör |
|---|---|---|---|
| Bakk Bence | `R0X2KR` | `BakkBence` | Architektúra- és bekötési diagramok, hardver/MQTT dokumentáció, képernyőképek, felhasználói útmutató, fő README és v1.0 Release |
| Kiss Dávid | `EDG24O` | `Hunty1` | Fizikai hardverprototípus megépítése, ESP32 firmware fejlesztése, valamint a konténerizált háttérrendszer (Docker, Mosquitto, Node-RED, ThingsBoard) konfigurálása |
| Demeter Attila | `JY133Z` | `Attila334` | Repository alapstruktúra és `.gitignore` kialakítása, rendszerarchitektúra, biztonsági dokumentáció, tesztjegyzőkönyv és bemutató forgatókönyv elkészítése |

