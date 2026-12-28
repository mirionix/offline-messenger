# Offline Messenger

**Messaging without the internet, without a server.**
**İnternetsiz və serversiz mesajlaşma sistemi.**

## About

Offline Messenger lets people write to each other when there is no internet or mobile network. The phone connects to a small radio device over Bluetooth Low Energy, and the devices talk to each other directly over long-range radio.

**The latest prototype is built with an STM32 microcontroller.**

```mermaid
flowchart LR
  A[Phone A] -- BLE --> B[Radio device]
  B -- long-range radio --> C[Radio device]
  C -- long-range radio --> D[Radio device]
  D -- BLE --> E[Phone B]
```

## How it works

- **No server.** Messages go straight from device to device.
- **Mesh principle.** A message can be passed from one device to the next to cover a wider area.
- **Device discovery.** Nearby devices find each other.
- **Real-time chat** in a simple mobile app.

## Where it helps

- Emergencies
- Areas with little or no internet access
- Any situation that needs a backup communication channel

## Authors

| | |
|---|---|
| [Mirkamil Quluzadə](https://github.com/mirionix) | Hardware engineer |
| Səbuhi Kazımzadə | Software engineer |

The project was presented publicly at a seminar in May 2026.

## Haqqında

Offline Messenger internet olmadan işləyən mesajlaşma sistemidir. Telefon cihaza Bluetooth (BLE) ilə qoşulur, cihazlar isə bir-biri ilə uzun məsafəli radio rabitəsi vasitəsilə birbaşa danışır. Mesaj bir cihazdan digərinə ötürülərək daha geniş əraziyə çata bilir. Son prototip STM32 mikrokontrolleri ilə hazırlanıb. Aparat hissəsi Mirkamil Quluzadəyə, proqram hissəsi Səbuhi Kazımzadəyə məxsusdur.

> This repository presents the project. Source code is not published.
> Bu repo layihəni təqdim edir. Kod paylaşılmır.
