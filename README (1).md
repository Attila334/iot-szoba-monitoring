# ESP32-alapú IoT szobamonitoring és vezérlőrendszer

> **Projektverzió:** 1.0.0  
> **Állapot:** dokumentációs csomag – a helyőrző személyes adatok és a valós futtatási bizonyítékok kitöltendők.

## 1. A projekt célja

A projekt egy ESP32 mikrokontrollerre épülő IoT-rendszer, amely DHT11 érzékelővel hőmérsékletet és páratartalmat mér, az adatokat MQTT-n keresztül továbbítja, OLED kijelzőn helyben megjeleníti, továbbá két relékimenetet biztosít. A relék a ThingsBoard felületéről küldött parancsok alapján vezérelhetők.

## 2. Rendszerfelépítés

- **Eszköz:** ESP32
- **Érzékelő:** DHT11 (GPIO 4)
- **Kimenetek:** kétcsatornás relémodul (GPIO 18 és GPIO 19)
- **Kezelőszerv:** nyomógomb (GPIO 15)
- **Kijelző:** 0,96 hüvelykes I²C OLED, SDA: GPIO 21, SCL: GPIO 22
- **Üzenetközvetítés:** MQTT
- **Feldolgozás és integráció:** Node-RED
- **Dashboard és vezérlés:** ThingsBoard
- **Fejlesztési/konténerkörnyezet:** Windows 11 és Docker

A részletes rendszerábra: [`docs/architecture/system-architecture.png`](docs/architecture/system-architecture.png). A szerkeszthető Draw.io forrás: [`docs/architecture/system-architecture.drawio`](docs/architecture/system-architecture.drawio).

## 3. Adatáramlás és kommunikáció

Az ESP32 a mért adatokat a következő telemetriai topicra publikálja:

`nyiregyhaza/iot_csapat/room01/telemetry`

A vezérlési parancsok topicja:

`nyiregyhaza/iot_csapat/room01/command`

A Node-RED feladata az MQTT-üzenetek fogadása, ellenőrzése és továbbítása a ThingsBoard felé, illetve a dashboardról érkező vezérlési parancsok MQTT-re publikálása. A pontos Node-RED flow és ThingsBoard integráció a telepített konfiguráció szerint ellenőrizendő. Részletek: [`docs/mqtt-interface.md`](docs/mqtt-interface.md).

## 4. Hardver és bekötés

A bekötési rajz: [`docs/images/hardware-wiring.png`](docs/images/hardware-wiring.png). Az alkatrészjegyzék, a GPIO-kiosztás és a biztonsági megfontolások a [`docs/hardware.md`](docs/hardware.md) fájlban találhatók.

**Fontos:** a relémodul tápfeszültségét és aktív logikai szintjét a konkrét modul adatlapja alapján kell ellenőrizni. Hálózati feszültségű fogyasztó bekötését csak megfelelő szaktudással, leválasztással és érintésvédelmi kialakítással szabad elvégezni.

## 5. Telepítés és indítás

1. Windows 11 alatt telepítsd a Docker Desktopot, és engedélyezd a szükséges virtualizációs/WSL 2 funkciókat.
2. A projekt gyökérkönyvtárába kerülő `docker-compose.yml` fájlt a csapat telepítési konfigurációja alapján használd.
3. Indítsd el a szolgáltatásokat a projekt gyökérkönyvtárából:

   ```bash
   docker compose up -d
   ```

4. Ellenőrizd a konténerek állapotát:

   ```bash
   docker compose ps
   ```

5. Nyisd meg a Node-RED és ThingsBoard szolgáltatást a saját Compose-konfigurációban megadott portokon.
6. Csatlakoztasd az ESP32-t a Wi-Fi-hálózathoz, és ellenőrizd az MQTT-kapcsolatot.

> A tényleges portok, hitelesítési adatok, image-verziók és környezeti változók a csapat `docker-compose.yml` és konfigurációs fájljai szerint töltendők ki. Jelszót és tokent ne tölts fel GitHubra.

## 6. Felhasználói útmutató

A helyi OLED-kezelést és a ThingsBoard dashboard használatát a [`docs/user-guide.md`](docs/user-guide.md) írja le. Az OLED öt oldalának konkrét tartalma és a gomb működése a végleges firmware-rel összevetendő.

## 7. Tesztelés és képernyőképek

A tesztelési ellenőrzőlista: [`demo/tests/test-checklist.md`](demo/tests/test-checklist.md). A működő Node-RED és ThingsBoard felületről készült, valódi képernyőképeket a `demo/screenshots/` mappába kell elhelyezni.

**A mappában szándékosan nincs generált vagy megtévesztő képernyőkép:** csak a saját gépen futó rendszer képeit töltsétek fel, például:
- `nodered-flow.png`
- `thingsboard-dashboard.png`
- `thingsboard-telemetry.png`

## 8. Készítők és felelősségi körök

| Név | Neptun-kód | GitHub-felhasználónév | Felelősségi kör |
|---|---|---|---|
| Bakk Bence | `R0X2KR` | `BakkBence` | Architektúra- és bekötési diagramok, hardver/MQTT dokumentáció, képernyőképek, felhasználói útmutató, fő README és v1.0 Release |
| Kiss Dávid | `EDG24O` | `Hunty1` | `KITÖLTENDŐ` |
| Demeter Attila | `JY133Z` | `Attila334` | `KITÖLTENDŐ` |

## Release – v1.0

A kiadás létrehozása csak a végleges kód, konfiguráció, teszteredmények és dokumentáció ellenőrzése után javasolt.

```bash
git add .
git commit -m "Complete IoT project documentation for v1.0"
git tag -a v1.0 -m "IoT system release v1.0"
git push origin main
git push origin v1.0
```

Ezután a GitHub-repozitórium **Releases → Draft a new release** menüpontjában válaszd ki a `v1.0` taget, adj meg címet (pl. `IoT System v1.0`), és publikáld a Release-t.
