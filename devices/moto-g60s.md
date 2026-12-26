# Motorola Moto G60s

MediaTek Helio G95 (MT6785), codename lisbon. Kernel: mainline Linux 7.3 with our drivers
([masterxq/linux](https://github.com/masterxq/linux)).

🟢 nice to use every day · 🟡 works with limits · 🔴 missing · ⚪ not tested

Last updated: 2026-12-25

## Living next to Android

Linux lives behind Android's user data and starts from one of the two boot slots; Android stays on the other one and
keeps all its data. A "Start Android" entry switches over. Installation:
[tuxling-installer](https://github.com/masterxq/tuxling-installer).

## Display and graphics

| Part | State | Notes |
|---|---|---|
| Display | 🟢 | 1080x2460 panel through mainline mediatek-drm (DSI, DSC bridge), backlight |
| Touch | 🟢 | own driver ilitek-tddi-spi |
| GPU | 🟢 | Mali-G76 MC4 with panfrost: OpenGL ES 3.1, Vulkan 1.3 (PanVK), frequency scaling |

## Video

| Part | State | Notes |
|---|---|---|
| Video decoder | 🟢 | H.264, HEVC, MPEG-2, MPEG-4, H.263, VP8, VP9, without firmware |
| Video encoder | 🟢 | H.264, HEVC |
| Format converter (MDP) | 🟢 | free driver, VA-API |
| Playback in apps | 🟡 | Firefox and the video player through VA-API |
| JPEG encoder | 🟢 | used for photos |

## Camera

Hardware image processor through our own libcamera pipeline handler: raw path, image processing, multi-frame
merge. Camera app: omacam.

| Part | State | Notes |
|---|---|---|
| Main camera (64 MP) | 🟢 | phase-detect autofocus |
| Ultra wide | 🟢 | multi-frame photos |
| Macro | 🟢 | usable as a magnifier |
| Front camera | 🟡 | one mode |
| Depth sensor | 🔴 | no driver |
| Flash and torch | 🟢 | |

## Modem

| Part | State | Notes |
|---|---|---|
| Mobile data (LTE) | 🟢 | ModemManager and NetworkManager |
| Calls | 🟢 | the call falls back to 2G; VoLTE missing |
| SMS | 🟢 | send, receive, delivery reports; SMS over IMS missing (only needed in networks without 2G/3G fallback) |
| Dual SIM | 🟢 | both cards active, separate cards for calls and data |

## Wireless

| Part | State | Notes |
|---|---|---|
| Wi-Fi | 🟢 | hotspot next to the Wi-Fi connection; stays connected in sleep (Wake on WLAN): traffic for the phone wakes it |
| Bluetooth | 🟢 | pairing, music (A2DP), headset with microphone (HFP, mSBC and CVSD) |
| GNSS | 🟡 | positions to geoclue; first fix takes minutes, later fixes about 25 s; satellite data (EPO) downloaded daily |
| NFC | 🟡 | reads tags and cards through neard; no card emulation (payment) |

## Sensors and input

| Part | State | Notes |
|---|---|---|
| Accelerometer, gyroscope, compass, light, proximity | 🟢 | through the sensor hub, screen rotation |
| Gestures | 🟢 | through the sensor hub, can wake the phone |
| Body proximity (SAR) | 🟡 | lowers transmit power near the body, tuning open |
| Fingerprint | 🟢 | unlocks the lock screen |
| Buttons | 🟢 | all four, including the assistant key |
| Vibration, status LED | 🟢 | |

## Audio

| Part | State | Notes |
|---|---|---|
| Speaker, earpiece, microphones | 🟢 | PipeWire |
| Call audio | 🟢 | |
| Headset over Bluetooth | 🟢 | music and calls (HFP), answer and hang up on the headset |

## Power

| Part | State | Notes |
|---|---|---|
| Battery gauge | 🟢 | own driver: percent, energy, power, capacity learning |
| Charging | 🟢 | up to 3 A at USB-PD 9 V, Quick Charge 2.0 at 9 V, direct charging up to 5.5 A at PPS chargers, charge limit, OTG; charging screen, also with the phone switched off |
| Sleep | 🟢 | deep sleep at 10 to 19 mA; calls, SMS and Wi-Fi traffic wake it |
| CPU frequency | 🟢 | |
| Thermal | 🟢 | throttles CPU and GPU |

## Other

| Part | State | Notes |
|---|---|---|
| microSD | 🟢 | |
| Watchdog | 🟢 | |
