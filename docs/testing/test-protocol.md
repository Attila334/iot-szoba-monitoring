# Tesztjegyzőkönyv

Az alábbi táblázat a rendszer normál működését, hibatűrését és biztonsági viselkedését vizsgáló teszteseteket rögzíti.

| Azonosító | Teszt tárgya | Előfeltétel | Művelet | Elvárt eredmény | Tényleges eredmény | Állapot |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T01** | Normál szenzoros adatküldés | A rendszer online, szenzor csatlakoztatva | Mérési ciklus lefutása | A telemetria JSON megjelenik az MQTT brokeren és a felületen | *Futtatásra vár* | PENDING |
| **T02** | Távoli aktuátorvezérlés | A rendszer online | Vezérlő üzenet küldése a `.../command` topicra | Az aktuátor állapota megváltozik a parancsnak megfelelően | *Futtatásra vár* | PENDING |
| **T03** | Hibás vagy hiányos üzenet | A rendszer online | Érvénytelen JSON vagy ismeretlen parancs küldése a `.../command` topicra | Az ESP32 nem fagy le, figyelmen kívül hagyja vagy hibát jelez | *Futtatásra vár* | PENDING |
| **T04** | Szenzorhiba kezelése | A rendszer online | Szenzor adatkábelének ideiglenes lehúzása | A rendszer hibás mérést/NaN-t detektál, nem küld hamis valós adatot | *Futtatásra vár* | PENDING |
| **T05** | MQTT broker kiesése | A rendszer működik | Broker elérhetetlenné tétele / hibás broker cím | Az ESP32 érzékeli a bontást és periodikusan újrapróbálkozik | *Futtatásra vár* | PENDING |
| **T06** | Internetkapcsolat megszakadása | A rendszer online | Wi-Fi router / hotspot kikapcsolása | Helyi működés folytatódik, kapcsolat figyelése aktív | *Futtatásra vár* | PENDING |
| **T07** | Edge / kliens újraindítása | Adatfolyam aktív | Kliens alkalmazás / dashboard újraindítása | Újraindulás után automatikusan újracsatlakozik és fogadja az adatokat | *Futtatásra vár* | PENDING |
| **T08** | Offline adatok megőrzése | Hálózati kapcsolat bontva | Új mérési értékek keletkezése offline állapotban | Az adatok lokálisan pufferelve maradnak (ha támogatott) vagy nem okoznak memóriahibát | *Futtatásra vár* | PENDING |
| **T09** | Kapcsolat helyreállítása és szinkronizálás | Hálózat korábban megszakadt | Wi-Fi kapcsolat visszakapcsolása | Az ESP32 automatikusan újracsatlakozik az MQTT brokerhez és folytatja a küldést | *Futtatásra vár* | PENDING |
| **T10** | Duplikált / sorrenden kívüli üzenet | A rendszer online | Ugyanazon parancs többszöri egymás utáni elküldése | Idempotens működés: az aktuátor stabilan a kívánt állapotban marad | *Futtatásra vár* | PENDING |
| **T11** | Jogosulatlan hozzáférési kísérlet | A rendszer online | Csatlakozási kísérlet hibás Wi-Fi jelszóval / idegen klienssel | Wi-Fi hálózat elutasítja a csatlakozást; topic-struktúra védi a kommunikációt | *Futtatásra vár* | PENDING |
