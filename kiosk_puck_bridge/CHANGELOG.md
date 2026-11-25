## 0.3.2

- Start with Home Assistant by default, so wake word arbitration keeps working after a reboot. Existing installs keep their own **Start on boot** setting.

## 0.3.1

- Rename the app to KioskMuse Bridge and clarify which ESPHome discoveries to ignore.

## 0.3.0

- Discover Kiosk Satellites through their existing wake word arbitration.
- Represent all discovered Kiosks with one virtual EchoMuse puck.
- Relay EchoMuse's arbitration result while each physical device keeps its
  own Assist connection.
