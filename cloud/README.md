# Node-RED Flow

## Szükséges bővítmény (Palette)
A flow futtatásához az alábbi extra csomag telepítése szükséges a Node-RED **Manage palette** menüjében (vagy a `package.json` alapján):
- `@flowfuse/node-red-dashboard` (Dashboard 2.0)

## Importálás és beállítás
1. Nyisd meg a Node-RED felületet (`http://localhost:1880`).
2. Kattints a jobb felső menüre ($\equiv$) -> **Import** -> válaszd ki a `flows.json` fájlt -> **Import**.
3. Ellenőrizd az MQTT node-okban a topicokat:
   - Telemetria fogadása: `iot_esp32/szenzor/adatok`
   - Vezérlési parancsok küldése: `iot_esp32/vezerles`
4. Nyisd meg a **http request** node-ot, és írd be az URL-be a saját ThingsBoard eszközöd **Access Token**-jét (`http://thingsboard:9090/api/v1/YOUR_THINGSBOARD_TOKEN/telemetry`).
5. Kattints a jobb felső sarokban a **Deploy** gombra.
