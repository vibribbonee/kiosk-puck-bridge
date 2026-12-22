# KioskMuse Bridge

One wake word for EchoMuse pucks and Kiosk Satellites. When both hear you, only one answers.

## Set up

1. In EchoMuse, turn on on-device wake detection and arbitration.
2. On each Kiosk, turn on **Wake word arbitration** with the same wake word as the pucks. Keep the window at **400 ms**.
3. Start this app and approve the `KIOSK-…` puck in EchoMuse.

It works when the log says **Virtual puck is ready to arbitrate**.

The bridge ignores its own **Bridge Voice Assistant** and **Bridge BT Proxy** discoveries. If you added that Voice Assistant before, disable its ESPHome entry.

## The wrong device answers?

- **Kiosks win too often:** lower **Kiosk level offset** by 5 and restart.
- **Pucks win too often:** raise it by 5 and restart.
- **Just one Kiosk:** change its own **Arbitration offset** (Voice Satellite → Wake Word → Wake Word Arbitration).
- **Both answer:** check both heard the same phrase and the Kiosk window is at least 400 ms.

## In EchoMuse

- **Bluetooth proxy → Waiting for HA:** open the virtual puck's **Config → Bluetooth**, pick **Device**, turn off **Bluetooth proxy**, and **Push config**. It has no Bluetooth radio.
- **Update available** on the virtual puck: ignore it. Update the bridge under **Settings → Apps** instead.

The bridge uses UDP port 2330 on this host.
