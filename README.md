# Irrinova Soil Monitor

Live dashboard for the Irrinova LoRa soil-monitoring field nodes (Field 1, Field 2, ...). It runs entirely in the browser:

1. Each field node (STM32 + SX1262) sends its sensor readings over LoRa every 10 minutes, starting with its name (`ID=field4`).
2. The receiver (ESP32 + SX1262 + SIM800L) publishes each reading as JSON to MQTT, over Wi-Fi or, when that is unavailable, GSM.
3. This page subscribes to the topics through the broker's secure WebSocket and shows the data.

- **Broker:** `wss://broker.hivemq.com:8884/mqtt`
- **Topics:** `sasya/field-node-4583/node/<field>/data` (retained JSON, one per field), `sasya/field-node-4583/gw/<gateway>/status` (`online` or `offline`), `sasya/field-node-4583/hist/<gateway>/<field>` (the readings the gateway has in memory, retained) and `sasya/field-node-4583/data` (every field, recorded by the logger PC)

You can change the broker, topic and login under **Connection settings** at the bottom of the page.

History comes from the logger PC, which records every packet in SQLite, filed under its field, and is reachable read-only through Tailscale Funnel (`SERVER` in `index.html`). The page loads the latest 200 packets of each field heard in the last 2 days and follows new ones live. **Download CSV** comes from the logger PC: the full history of one field, or of all fields with a `device` column. When the logger PC is offline, it falls back to the packets the page has (saved in the browser, plus everything received while the page is open).

**Water probes:** the nodes send the measured resistance of each probe in ohms (`W1`, `W2`), or `OPEN` / `SHORT`. The page decides what is wet or dry from the limits set under **Water probe limits**, per field and probe, saved in that browser or app only (default: water below 200 kΩ). Older node firmware sends only `1` (water) or `0` (dry), which is shown as before.
