# Hardverleírás és bekötés

## 1. Alkatrészjegyzék (BOM)

| Megnevezés | Mennyiség | Funkció / megjegyzés |
|---|---:|---|
| ESP32 fejlesztőpanel | 1 | Központi mikrokontroller, Wi-Fi és GPIO |
| DHT11 modul vagy érzékelő | 1 | Hőmérséklet- és páratartalom-mérés |
| Kétcsatornás relémodul | 1 | Két külön vezérelhető kimenet |
| Nyomógomb | 1 | Helyi kezelőszerv / oldalváltás – firmware szerint ellenőrizendő |
| 0,96” I²C OLED kijelző | 1 | Helyi információmegjelenítés |
| Breadboard és jumper vezetékek | szükség szerint | Kisfeszültségű összeköttetések |
| USB-kábel és megfelelő tápegység | 1 | ESP32 tápellátása/programozása |

A modulok pontos típusa, tápfeszültsége és áramfelvétele a ténylegesen használt alkatrészek alapján egészítendő ki.

## 2. GPIO-kiosztás

| Eszköz | ESP32 csatlakozás | Megjegyzés |
|---|---|---|
| DHT11 adat | GPIO 4 | A DHT11 adatvezetékére |
| Relé 1 vezérlés | GPIO 18 | IN1 |
| Relé 2 vezérlés | GPIO 19 | IN2 |
| Nyomógomb | GPIO 15 | A firmware-ben beállított felhúzás/lehúzás szerint |
| OLED SDA | GPIO 21 | I²C adat |
| OLED SCL | GPIO 22 | I²C órajel |
| Közös föld | GND | A kisfeszültségű modulok közös referencia-pontja, a modulok előírásainak megfelelően |
| Táp | 3V3 / 5V | Csak a modul adatlapjának megfelelően |

## 3. Bekötési vázlat

A `docs/images/hardware-wiring.png` fájl áttekintő bekötési vázlat. A pontos táp- és jelszinteket a konkrét modulok felirata és adatlapja alapján kell véglegesíteni.

## 4. Tápellátás és érintésvédelem

- Az ESP32 GPIO-k 3,3 V logikai szintűek; a GPIO-ra 5 V közvetlenül nem vezethető.
- Ellenőrizni kell, hogy a relémodul bemenete 3,3 V-os vezérlőjellel megbízhatóan működik-e. Ha nem, megfelelő illesztőáramkör szükséges.
- A relémodul tekercsének tápellátását a modul dokumentációja szerint kell kialakítani. A relétekercs áramát ne a GPIO-ról vedd.
- A DHT11 és az OLED tápfeszültségét a konkrét modul adatlapja szerint válaszd meg. Egyes OLED-modulok 5 V tápot is elfogadnak, de az I²C logikai szint ettől még nem feltétlenül 5 V-tűrő.
- A GND-közösséget csak a kisfeszültségű oldalon, a kapcsolási kialakításnak megfelelően alakítsd ki.
- Hálózati feszültségű fogyasztót ne szerelj breadboardra. A hálózati oldali bekötést zárt, megfelelő szigetelésű és tehermentesített dobozban, megfelelő biztosítással és érintésvédelemmel, hozzáértő személy végezze.
- A relé érintkezőinek névleges feszültségét és áramát nem szabad túllépni. Induktív terhelésnél különösen fontos a megfelelő méretezés és zavarelnyomás.
- A rendszer első tesztjét kizárólag leválasztott, veszélytelen kisfeszültségű tesztterheléssel végezd.

## 5. Ellenőrzési pontok

1. ESP32 tápellátása stabil.
2. DHT11 helyes adatot szolgáltat.
3. OLED I²C címe és kijelzőmérete megfelel a firmware beállításainak.
4. A GPIO 18 és 19 relévezérlés nem terheli túl az ESP32-t.
5. A gomb bemenete stabil, pergésmentesített.
6. A bekötést feszültségmentes állapotban ellenőrizd.
