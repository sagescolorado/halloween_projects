# Interactive Talking Jack-o'-Lantern

**Status:** Working · **Category:** Holiday

Pumpkin with a WS2812B face that turns red, talks and records a 10-second video when someone gets close; clips upload to the website gallery.

## Hardware
- Raspberry Pi 5 ('pumpkin') + Camera Module 3
- Arduino UNO R4 WiFi over USB serial
- 30-pixel WS2812B strip (mouth 1-4 & 27-30, eyes 6-25)
- PIR + HC-SR04 ultrasonic sensor (~10 in trigger)
- Six 12 V warm-white LED modules via MOSFET
- GeeekPi PD power board, Bluetooth speaker

## Software
- Pumpkin_UNO_R4_3x12_WS2812B.ino
- pumpkin_pi_reactions.py
- pumpkin_upload.py (gallery upload)

## Features
- Soft white idle glow
- Scare: red face, BOO / evil laugh, spoken messages, kid-friendly songs
- 10-second video capture published to sagescolorado.com/halloween/

## Next steps
- [ ] Poseable PVC-skeleton wolfman prop

## Code
Source runs on: **Pi 5 'pumpkin' (~/pumpkin)**. Push updates from that machine with [`sync-to-github.sh`](https://github.com/sagescolorado/sagescolorado.github.io/blob/main/tools/sync-to-github.sh):

```bash
./sync-to-github.sh halloween_projects /path/to/project
```

## Secrets
Wi-Fi, MQTT, API keys and tokens live in a git-ignored `.env` (see `.env.example`) — never in committed code.

---
Part of the [Sages Colorado project portfolio](https://sagescolorado.github.io/).
