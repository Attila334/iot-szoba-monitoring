# Felhasználói útmutató

## 1. A rendszer indítása

1. Kapcsold az ESP32-t a megfelelő USB-tápegységre.
2. Ellenőrizd, hogy a Wi-Fi- és MQTT-kapcsolat létrejött-e.
3. Indítsd el a Docker Compose környezet szolgáltatásait.
4. Nyisd meg a Node-RED és ThingsBoard felületet a projekt konfigurációjában megadott címeken.
5. Ellenőrizd, hogy a dashboardon megjelenik-e a hőmérséklet és a páratartalom.

## 2. OLED kijelző

A projekt 0,96 hüvelykes, 128×64 pixeles I²C OLED kijelzőt használ (SDA: GPIO 21, SCL: GPIO 22). A firmware öt kijelzőoldalt kezel. Az alábbi táblázat kitöltendő a végleges ESP32-program tényleges képernyőtartalma és gombkezelése alapján; nem szabad feltételezett funkciót kész tényként dokumentálni.

| Oldal | Megjelenített információ | Kezelés |
|---|---|---|
| 1. oldal | Főképernyő – pontos tartalom ellenőrizendő | Gomb / firmware szerint |
| 2. oldal | Hőmérséklet – ellenőrizendő | Gomb / firmware szerint |
| 3. oldal | Páratartalom – ellenőrizendő | Gomb / firmware szerint |
| 4. oldal | Reléállapotok – ellenőrizendő | Gomb / firmware szerint |
| 5. oldal | Wi-Fi/MQTT vagy rendszerállapot – ellenőrizendő | Gomb / firmware szerint |

A gomb rövid és hosszú megnyomásának pontos funkcióját a firmware alapján kell megadni. Ha a gomb csak oldalváltásra szolgál, ezt kell feltüntetni.

## 3. ThingsBoard dashboard

1. Jelentkezz be a projekt ThingsBoard példányába.
2. Nyisd meg az ESP32 / room01 eszközhöz rendelt dashboardot.
3. Ellenőrizd a hőmérséklet- és páratartalom-widgetek frissülését.
4. A relévezérlő widgetekkel küldj parancsot az 1. és 2. relének.
5. Ellenőrizd, hogy a dashboardon megjelenő állapot megegyezik-e az ESP32 visszajelzésével.
6. Hiba esetén ellenőrizd az MQTT-kapcsolatot, a Node-RED flow-t és az eszköz logjait.

## 4. Hibakeresés

| Jelenség | Ellenőrzés |
|---|---|
| Nincs szenzoradat | DHT11 bekötése, GPIO 4, tápellátás, szenzor olvasási hiba |
| Nincs OLED-kép | SDA/SCL, I²C-cím, kijelzőtáp és inicializálás |
| Nincs MQTT-adat | Wi-Fi, broker címe, topic, klienskapcsolat |
| Nem működik a relé | GPIO 18/19, aktív LOW/HIGH logika, relémodul tápja |
| Dashboard nem frissül | Node-RED flow, ThingsBoard kapcsolat és token |
| Gomb nem reagál | GPIO 15, felhúzás/lehúzás, pergésmentesítés |

## 5. Biztonság

A relévezérelt hálózati fogyasztóhoz ne nyúlj működés közben. A hálózati oldali szerelést és ellenőrzést megfelelő szakképzettségű személy végezze.
