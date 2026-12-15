# Biztonsági dokumentáció

## 1. Támadási felület elemzése
A rendszer főbb támadási felületei:
* **Vezeték nélküli hálózat (Wi-Fi):** Az ESP32 és a helyi router közötti kommunikáció.
* **MQTT kommunikációs csatorna:** A mikrokontroller és a nyilvános MQTT broker (`broker.hivemq.com`) közötti adatforgalom.
* **Forráskód és konfigurációs fájlok:** A Wi-Fi hitelesítő adatok és topic-nevek illetéktelen nyilvánosságra kerülése.

## 2. Hitelesítés és jogosultságok
* **Wi-Fi:** WPA2-PSK titkosítással és jelszóval védett helyi hálózat.
* **MQTT Broker:** A fejlesztési és demonstrációs fázisban nyilvános HiveMQ sandbox broker kerül használatra, amely nem igényel felhasználónév/jelszó párost. A logikai elkülönítést az egyedi topic-struktúra (`nyiregyhaza/iot_csapat/room01/...`) biztosítja.

## 3. Titkok kezelése
* A repository **nem tartalmaz** valódi Wi-Fi jelszavakat vagy érzékeny hitelesítő adatokat.
* A konfigurációs sablont a `firmware/include/secrets.h.example` fájl tartalmazza.
* A valódi adatokat tároló `secrets.h` fájl a `.gitignore` állományban ki van zárva a verziókezelésből.

## 4. Nyitott hálózati portok
* **TCP 1883:** Szabványos, titkosítatlan MQTT kommunikációs port a `broker.hivemq.com` felé (kimenő kapcsolat az ESP32 részéről; a mikrokontroller nem nyit befelé figyelő portot az internet felé).

## 5. TLS használata / hiányának indoklása
* A jelenlegi verzió a standard `1883`-as portot használja TLS (`8883`) nélkül.
* **Indoklás:** Oktatási és demonstrációs környezetben a nyilvános tesztbroker egyszerűbb elérhetősége, a gyorsabb hibakeresés (Wireshark/MQTT kliens tesztelés) és az ESP32 memória/processzor erőforrásainak kímélése miatt került mellőzésre a tanúsítványkezelés.

## 6. Végrehajtott biztonsági fejlesztések
1. **Konfiguráció szeparálása:** A hardveres és hálózati paraméterek kiszervezése külön `secrets.h` állományba és `.gitignore` védelem alá helyezése.
2. **Topic-szeparáció:** Egyedi, több szintű topic-névtér (`nyiregyhaza/iot_csapat/room01/`) használata a nyilvános brokeren az ütközések és véletlen felülírások elkerülésére.

## 7. Fennmaradó kockázatok
* A titkosítatlan MQTT forgalom (TCP 1883) hálózati lehallgatás esetén olvasható, illetve a topic-név ismeretében harmadik fél is publikálhat üzeneteket a nyilvános brokeren. Éles környezetben privát broker, felhasználói autentikáció és MQTTS (TLS 8883) bevezetése szükséges.
