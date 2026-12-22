<img src="kiosk_puck_bridge/icon.png" alt="" width="64" height="64" align="right">

# KioskMuse Bridge

One wake word for your EchoMuse pucks and Kiosk Satellites. When both hear you, only one answers.

[![Add the KioskMuse Bridge repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fvibribbonee%2Fkiosk-puck-bridge)

```mermaid
flowchart LR
    K["Kiosk Satellites"] -->|heard it| B["KioskMuse Bridge"]
    B -->|as one puck| E{"EchoMuse picks the closest"}
    P["EchoMuse pucks"] -->|heard it| E
    E --> W["One device answers"]
```

## Set up

You need Home Assistant OS with EchoMuse on it, and the same wake word on every device.

1. In EchoMuse, turn on on-device wake detection and arbitration.
2. On each Kiosk, turn on **Wake word arbitration**. Leave the window at **400 ms**.
3. Add the repository with the button above, then install and start **KioskMuse Bridge**.
4. In EchoMuse, approve the new `KIOSK-…` puck.

The log says **Virtual puck is ready to arbitrate** when it works.

Home Assistant may briefly discover **Bridge Voice Assistant** and **Bridge BT Proxy**. The bridge ignores them for you; if they stay, press **Ignore**.

![The two discovered cards with their Ignore buttons highlighted](docs/ignore-bridge-discovery.png)

## The wrong device answers?

- **Kiosks win too often:** lower **Kiosk level offset** by 5 and restart the bridge.
- **Pucks win too often:** raise it by 5 and restart.
- **Just one Kiosk:** change its own **Arbitration offset**.

[All settings and troubleshooting](kiosk_puck_bridge/DOCS.md) · [MIT license](LICENSE)
