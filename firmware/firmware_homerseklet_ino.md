#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <DHT.h>
#include <WiFi.h>
#include <PubSubClient.h>
#include <time.h>
#include "secrets.h"

const char* ssid = WIFI_SSID;
const char* password = WIFI_PASSWORD;
const char* mqtt_server = MQTT_SERVER;

const char* pub_topic = MQTT_PUB_TOPIC;
const char* sub_topic = MQTT_SUB_TOPIC;

const char* ntpServer = "pool.ntp.org";
const char* tzInfo = "CET-1CEST,M3.5.0,M10.5.0/3";

WiFiClient espClient;
PubSubClient client(espClient);

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

#define DHTPIN 4
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

#define RELAY1_PIN 18
#define RELAY2_PIN 19
#define BUILTIN_LED 2
#define BOOT_BTN 0
#define EXT_BTN 15

bool relay1State = false;
bool relay2State = false;
bool autoMode = true;
float tempThreshold = 23.0;
float alertThreshold = 23.0;

float currentTemp = 0.0;
float currentHum = 0.0;
float currentHeatIndex = 0.0;
String currentComfort = "OPTIMALIS";
bool currentAlert = false;
bool sensorError = false;

int currentPage = 0;
unsigned long lastSend = 0;
unsigned long lastClockTick = 0;
unsigned long lastReconnectAttempt = 0;
bool lastBootState = HIGH;
bool lastExtState = HIGH;

String getComfortLevel(float tempC, float hum) {
  if (tempC > alertThreshold) return "TUL MELEG";
  if (tempC < 19.0) return "HUVOS";
  if (hum < 35.0) return "SZARAZ LEVEGO";
  if (hum > 65.0) return "FULLEDT / PARAS";
  return "OPTIMALIS";
}

String getTimeString() {
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo, 10)) {
    return "--:--:--";
  }
  char buf[16];
  strftime(buf, sizeof(buf), "%H:%M:%S", &timeinfo);
  return String(buf);
}

String getDateString() {
  struct tm timeinfo;
  if (!getLocalTime(&timeinfo, 10)) {
    return "----.--.--";
  }
  char buf[16];
  strftime(buf, sizeof(buf), "%Y.%m.%d.", &timeinfo);
  return String(buf);
}

void setRelays(bool r1, bool r2) {
  // Active-LOW relé modul vezérlése
  digitalWrite(RELAY1_PIN, r1 ? LOW : HIGH);
  digitalWrite(RELAY2_PIN, r2 ? LOW : HIGH);
}

void drawOLED(); // Előre deklarálás azonnali frissítéshez

void handleCommand(const String& msg) {
  String cleanMsg = msg;
  cleanMsg.trim();
  if (cleanMsg.length() == 0) return;

  bool stateChanged = false;

  // 1. Szöveges parancsok támogatása (Node-RED gombok)
  if (cleanMsg.indexOf("AUTO") >= 0) {
    autoMode = true;
    stateChanged = true;
    Serial.println("[RENDSZER] Uzemmod atvaltva: AUTOMATIKUS");
  } else if (cleanMsg.indexOf("R1_ON") >= 0) {
    autoMode = false;
    relay1State = true;
    stateChanged = true;
    Serial.println("[VEZERLES] 1. rele (Hutes): BEKAPCSOLVA (Manualis)");
  } else if (cleanMsg.indexOf("R1_OFF") >= 0) {
    autoMode = false;
    relay1State = false;
    stateChanged = true;
    Serial.println("[VEZERLES] 1. rele (Hutes): KIKAPCSOLVA (Manualis)");
  } else if (cleanMsg.indexOf("R2_ON") >= 0) {
    autoMode = false;
    relay2State = true;
    stateChanged = true;
    Serial.println("[VEZERLES] 2. rele (Vilagitas): BEKAPCSOLVA (Manualis)");
  } else if (cleanMsg.indexOf("R2_OFF") >= 0) {
    autoMode = false;
    relay2State = false;
    stateChanged = true;
    Serial.println("[VEZERLES] 2. rele (Vilagitas): KIKAPCSOLVA (Manualis)");
  }
  // 2. JSON parancsok támogatása (pl. {"relay1": true, "relay2": false} vagy {"autoMode": true})
  else if (cleanMsg.startsWith("{") && cleanMsg.endsWith("}")) {
    if (cleanMsg.indexOf("\"autoMode\"") >= 0) {
      if (cleanMsg.indexOf("true") >= 0 || cleanMsg.indexOf(":1") >= 0 || cleanMsg.indexOf(": 1") >= 0) {
        autoMode = true;
        stateChanged = true;
        Serial.println("[RENDSZER] JSON: Uzemmod atvaltva: AUTOMATIKUS");
      }
    }
    int r1Idx = cleanMsg.indexOf("\"relay1\"");
    if (r1Idx >= 0) {
      String sub = cleanMsg.substring(r1Idx);
      int commaIdx = sub.indexOf(',');
      if (commaIdx > 0) sub = sub.substring(0, commaIdx);
      if (sub.indexOf("true") >= 0 || sub.indexOf("1") >= 0) {
        autoMode = false;
        relay1State = true;
        stateChanged = true;
        Serial.println("[VEZERLES] JSON: 1. rele BEKAPCSOLVA");
      } else if (sub.indexOf("false") >= 0 || sub.indexOf("0") >= 0) {
        autoMode = false;
        relay1State = false;
        stateChanged = true;
        Serial.println("[VEZERLES] JSON: 1. rele KIKAPCSOLVA");
      }
    }
    int r2Idx = cleanMsg.indexOf("\"relay2\"");
    if (r2Idx >= 0) {
      String sub = cleanMsg.substring(r2Idx);
      int commaIdx = sub.indexOf(',');
      if (commaIdx > 0) sub = sub.substring(0, commaIdx);
      if (sub.indexOf("true") >= 0 || sub.indexOf("1") >= 0) {
        autoMode = false;
        relay2State = true;
        stateChanged = true;
        Serial.println("[VEZERLES] JSON: 2. rele BEKAPCSOLVA");
      } else if (sub.indexOf("false") >= 0 || sub.indexOf("0") >= 0) {
        autoMode = false;
        relay2State = false;
        stateChanged = true;
        Serial.println("[VEZERLES] JSON: 2. rele KIKAPCSOLVA");
      }
    }
  }

  if (!stateChanged) {
    Serial.println("[FIGYELMEZTETES] Ismeretlen vagy ervenytelen parancs figyelmen kivul hagyva.");
    return;
  }

  if (autoMode && !sensorError) {
    relay1State = (currentTemp >= tempThreshold);
    relay2State = false;
  }

  setRelays(relay1State, relay2State);
  drawOLED();
}

void callback(char* topic, byte* payload, unsigned int length) {
  String msg = "";
  msg.reserve(length + 1);
  for (unsigned int i = 0; i < length; i++) {
    msg += (char)payload[i];
  }
  Serial.print("[MQTT] Vezerlesi parancs erkezett (");
  Serial.print(topic);
  Serial.print("): ");
  Serial.println(msg);

  handleCommand(msg);
}

void setup_wifi() {
  delay(10);
  Serial.print("[WIFI] Csatlakozas a halozathoz: ");
  Serial.println(ssid);
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  unsigned long startAttempt = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - startAttempt < 10000) {
    delay(500);
    Serial.print(".");
  }

  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\n[WIFI] Sikeres csatlakozas!");
    Serial.print("[WIFI] Kapott IP-cim: ");
    Serial.println(WiFi.localIP());
    Serial.println("[IDO] Pontos ido szinkronizalasa (NTP)...");
    configTzTime(tzInfo, ntpServer);
  } else {
    Serial.println("\n[WIFI] Nem sikerult csatlakozni, indulas OFFLINE uzemmodban!");
  }
}

bool tryReconnectMQTT() {
  if (WiFi.status() != WL_CONNECTED) {
    return false;
  }
  Serial.print("[MQTT] Csatlakozas a brokerhez... ");
  String clientId = "ESP32_IoT_" + String(random(0xffff), HEX);
  if (client.connect(clientId.c_str())) {
    Serial.println("SIKERES!");
    client.subscribe(sub_topic, 1);
    Serial.print("[MQTT] Feliratkozva a csatornara (QoS 1): ");
    Serial.println(sub_topic);
    return true;
  } else {
    Serial.print("SIKERTELEN, hibakod: ");
    Serial.println(client.state());
    return false;
  }
}

void drawOLED() {
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);

  display.setTextSize(1);
  display.setCursor(108, 1);
  display.print(currentPage + 1);
  display.print("/5");
  display.drawLine(0, 11, 128, 11, SSD1306_WHITE);

  if (currentPage == 0) {
    display.setCursor(0, 1);
    display.print("FOKEPERNYO");

    display.setTextSize(2);
    display.setCursor(16, 17);
    display.print(getTimeString());

    display.setTextSize(1);
    display.setCursor(34, 37);
    display.print(getDateString());

    display.drawLine(0, 48, 128, 48, SSD1306_WHITE);
    display.setCursor(2, 53);
    if (sensorError) {
      display.print("SZENZOR HIBA!");
    } else {
      display.print(currentTemp, 1);
      display.print("C | ");
      display.print(currentHum, 0);
      display.print("%");
    }

    if (autoMode) {
      display.drawRoundRect(88, 51, 38, 12, 2, SSD1306_WHITE);
      display.setCursor(95, 53);
      display.print("AUTO");
    } else {
      display.fillRoundRect(88, 51, 38, 12, 2, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
      display.setCursor(98, 53);
      display.print("MAN");
      display.setTextColor(SSD1306_WHITE);
    }

  } else if (currentPage == 1) {
    display.setCursor(0, 1);
    display.print("KLIMA ADATOK");

    display.setCursor(2, 15);
    display.print("HOMERSEKLET");
    display.setTextSize(2);
    display.setCursor(2, 27);
    if (sensorError) {
      display.print("ERR");
    } else {
      display.print(currentTemp, 1);
      display.setTextSize(1);
      display.print("C");
    }

    display.drawLine(66, 15, 66, 44, SSD1306_WHITE);

    display.setCursor(72, 15);
    display.print("PARATART.");
    display.setTextSize(2);
    display.setCursor(72, 27);
    if (sensorError) {
      display.print("ERR");
    } else {
      display.print(currentHum, 0);
      display.setTextSize(1);
      display.print("%");
    }

    display.drawLine(0, 48, 128, 48, SSD1306_WHITE);
    if (sensorError) {
      display.fillRoundRect(0, 50, 128, 14, 2, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
      display.setCursor(16, 53);
      display.print("! DHT11 SZENZOR HIBA !");
      display.setTextColor(SSD1306_WHITE);
    } else if (currentAlert) {
      display.fillRoundRect(0, 50, 128, 14, 2, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
      display.setCursor(10, 53);
      display.print("! RIASZTAS (>23.0C) !");
      display.setTextColor(SSD1306_WHITE);
    } else {
      display.setCursor(0, 53);
      display.print("Statusz: NORMAL");
    }

  } else if (currentPage == 2) {
    display.setCursor(0, 1);
    display.print("HOERZET & KOMFORT");

    display.setCursor(0, 18);
    display.print("Hoerzet:");
    display.setTextSize(2);
    display.setCursor(54, 15);
    if (sensorError) {
      display.print("ERR");
    } else {
      display.print(currentHeatIndex, 1);
      display.setTextSize(1);
      display.print(" C");
    }

    display.drawLine(0, 38, 128, 38, SSD1306_WHITE);
    display.setCursor(0, 43);
    display.print("Komfort szint:");
    display.setCursor(0, 54);
    display.print("> ");
    display.print(sensorError ? "NINCS ADAT" : currentComfort);

  } else if (currentPage == 3) {
    display.setCursor(0, 1);
    display.print("VEZERLES ");
    display.print(autoMode ? "[AUTO]" : "[MAN]");

    if (relay1State) {
      display.fillRoundRect(2, 16, 60, 45, 4, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
    } else {
      display.drawRoundRect(2, 16, 60, 45, 4, SSD1306_WHITE);
      display.setTextColor(SSD1306_WHITE);
    }
    display.setCursor(10, 20);
    display.print("RELE 1");
    display.setCursor(10, 30);
    display.print("(Hutes)");
    display.setTextSize(2);
    display.setCursor(18, 42);
    display.print(relay1State ? "BE" : "KI");

    display.setTextSize(1);
    if (relay2State) {
      display.fillRoundRect(66, 16, 60, 45, 4, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
    } else {
      display.drawRoundRect(66, 16, 60, 45, 4, SSD1306_WHITE);
      display.setTextColor(SSD1306_WHITE);
    }
    display.setCursor(74, 20);
    display.print("RELE 2");
    display.setCursor(74, 30);
    display.print("(Lampa)");
    display.setTextSize(2);
    display.setCursor(82, 42);
    display.print(relay2State ? "BE" : "KI");

    display.setTextColor(SSD1306_WHITE);

  } else {
    display.setCursor(0, 1);
    display.print("HALOZATI ADATOK");

    display.setCursor(0, 16);
    display.print("WiFi: ");
    display.print(WiFi.status() == WL_CONNECTED ? "CSATLAKOZVA" : "OFFLINE");

    display.setCursor(0, 28);
    display.print("IP:   ");
    display.print(WiFi.status() == WL_CONNECTED ? WiFi.localIP().toString() : "0.0.0.0");

    display.setCursor(0, 40);
    display.print("Jel:  ");
    display.print(WiFi.status() == WL_CONNECTED ? String(WiFi.RSSI()) + "dBm" : "N/A");
    display.print(" | MQTT:");
    display.print(client.connected() ? "OK" : "NO");

    display.setCursor(0, 52);
    display.print("Fut:  ");
    display.print(millis() / 1000);
    display.print(" mp");
  }

  display.display();
}

void setup() {
  Serial.begin(115200);
  delay(200);
  Serial.println("\n=== IoT Okosotthon Vezerlo Rendszer Indul ===");

  dht.begin();

  pinMode(RELAY1_PIN, OUTPUT);
  pinMode(RELAY2_PIN, OUTPUT);
  pinMode(BUILTIN_LED, OUTPUT);
  pinMode(BOOT_BTN, INPUT_PULLUP);
  pinMode(EXT_BTN, INPUT_PULLUP);

  setRelays(false, false);
  digitalWrite(BUILTIN_LED, LOW);

  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    display.begin(SSD1306_SWITCHCAPVCC, 0x3D);
  }

  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.setTextSize(1);
  display.setCursor(10, 28);
  display.println("IoT Rendszer indul...");
  display.display();

  setup_wifi();
  client.setServer(mqtt_server, MQTT_PORT);
  client.setCallback(callback);
  client.setBufferSize(512);
}

void loop() {
  unsigned long now = millis();

  if (!client.connected()) {
    if (now - lastReconnectAttempt > 5000) {
      lastReconnectAttempt = now;
      if (tryReconnectMQTT()) {
        lastReconnectAttempt = 0;
      }
    }
  } else {
    client.loop();
  }

  bool bootState = digitalRead(BOOT_BTN);
  bool extState = digitalRead(EXT_BTN);

  if ((lastBootState == HIGH && bootState == LOW) || (lastExtState == HIGH && extState == LOW)) {
    delay(50);
    if (digitalRead(BOOT_BTN) == LOW || digitalRead(EXT_BTN) == LOW) {
      currentPage = (currentPage + 1) % 5;
      Serial.print("[KIJELZO] Lapozas a kovetkezo oldalra: ");
      Serial.print(currentPage + 1);
      Serial.println("/5");
      drawOLED();
    }
  }
  lastBootState = bootState;
  lastExtState = extState;

  if (currentPage == 0 && now - lastClockTick >= 1000) {
    lastClockTick = now;
    drawOLED();
  }

  if (now - lastSend > 2000) {
    lastSend = now;

    float h = dht.readHumidity();
    float t = dht.readTemperature();

    if (isnan(h) || isnan(t)) {
      sensorError = true;
      currentAlert = false;
      digitalWrite(BUILTIN_LED, LOW);
      Serial.println("[HIBA] Nem sikerult kiolvasni a DHT11 szenzort!");
      drawOLED();

      if (client.connected()) {
        String errPayload = "{\"device_id\":\"esp32-room01\","
                            "\"sensorStatus\":\"ERROR\","
                            "\"status\":\"ERROR\","
                            "\"error\":\"DHT11_READ_FAILED\","
                            "\"temperature\":null,"
                            "\"humidity\":null,"
                            "\"relay1\":" + String(relay1State ? 1 : 0) + ","
                            "\"relay2\":" + String(relay2State ? 1 : 0) + "}";
        client.publish(pub_topic, errPayload.c_str());
      }
      return;
    }

    sensorError = false;
    currentTemp = t;
    currentHum = h;
    currentHeatIndex = dht.computeHeatIndex(t, h, false);
    currentComfort = getComfortLevel(t, h);

    if (autoMode) {
      relay1State = (t >= tempThreshold);
      relay2State = false;
      setRelays(relay1State, relay2State);
    }

    currentAlert = (t > alertThreshold);
    digitalWrite(BUILTIN_LED, currentAlert ? HIGH : LOW);

    drawOLED();

    Serial.print("[MERES] Ido: ");
    Serial.print(getTimeString());
    Serial.print(" | Homerseklet: ");
    Serial.print(t, 1);
    Serial.print(" C | Paratartalom: ");
    Serial.print(h, 1);
    Serial.print(" % | Hoerzet: ");
    Serial.print(currentHeatIndex, 1);
    Serial.print(" C (");
    Serial.print(currentComfort);
    Serial.print(") | Rele1: ");
    Serial.print(relay1State ? "BE" : "KI");
    Serial.print(" | Rele2: ");
    Serial.print(relay2State ? "BE" : "KI");
    Serial.println(currentAlert ? " | [!] MAGAS HOMERSEKLET RIASZTAS!" : "");

    if (client.connected()) {
      String payload = "{\"device_id\":\"esp32-room01\","
                       "\"sensorStatus\":\"OK\","
                       "\"status\":\"OK\","
                       "\"temperature\":" + String(t, 1) + ","
                       "\"humidity\":" + String(h, 1) + ","
                       "\"heatIndex\":" + String(currentHeatIndex, 1) + ","
                       "\"comfort\":\"" + currentComfort + "\","
                       "\"time\":\"" + getTimeString() + "\","
                       "\"relay1\":" + String(relay1State ? 1 : 0) + ","
                       "\"relay2\":" + String(relay2State ? 1 : 0) + ","
                       "\"autoMode\":" + String(autoMode ? 1 : 0) + ","
                       "\"tempAlert\":" + String(currentAlert ? 1 : 0) + ","
                       "\"rssi\":" + String(WiFi.RSSI()) + "}";

      client.publish(pub_topic, payload.c_str());
    }
  }
}