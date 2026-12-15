# Demonstrációs forgatókönyv

## 1. Előkészítési lépések
1. A hardver (ESP32, szenzorok, aktuátorok) tápellátásának csatlakoztatása.
2. Wi-Fi hálózat (hotspot vagy router) elindítása, amelyhez az ESP32 csatlakozik.
3. Kliens / Dashboard felület megnyitása és csatlakozás a `broker.hivemq.com` MQTT brokerhez.
4. Feliratkozás a `nyiregyhaza/iot_csapat/room01/telemetry` topicra.

## 2. Online demonstráció menete
1. **Szenzoradatok érkezése:** Az ESP32 által küldött valós (vagy szimulált) mérési adatok megjelenésének bemutatása a dashboardon és a terminálban.
2. **Távoli aktuátorvezérlés:** Vezérlő üzenet küldése a `nyiregyhaza/iot_csapat/room01/command` topicra, az aktuátor azonnali reakciójának szemléltetése.
3. **Automatizált döntés:** Határérték túllépésének szimulálása (pl. melegítés / párásítás) és az automatikus vezérlési szabály működésének bemutatása.

## 3. Offline működés és helyreállítás demonstrálása
1. **Kapcsolat megszakítása:** A Wi-Fi kapcsolat ideiglenes lekapcsolása.
2. **Helyi működés:** Annak igazolása, hogy az eszköz nem fagy le, a lokális mérés és védelmi logika továbbra is fut, az adatok lokálisan pufferelődnek.
3. **Helyreállás és szinkronizálás:** A Wi-Fi visszakapcsolása után az automatikus MQTT újracsatlakozás és a normál adatfolyam helyreállásának bemutatása.
