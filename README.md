<p align="center"><img src="banner.jpg" alt="tuxling" width="800"></p>

# tuxling

tuxling is working towards a Linux phone you can use every day as a real alternative to the usual phone operating
systems. It looks at the problems today's Linux phones still have and tries out ideas that might solve them.

Some of these are everyday annoyances: messengers that miss messages while the phone is asleep, apps without a way
back, important programs without a mobile interface. Others are bigger, like using the phone in the car.

The base is Debian with Plasma Mobile and a mainline kernel with our own drivers. The desktop Linux apps provide a
solid foundation; much of the work is making them comfortable on a small touch screen.

The name is a little Tux: Linux, small enough for your pocket.

> **Not everything is published yet.** Some parts still live in private repositories.

## What it can do

- **Saving energy:** apps do their background work in shared wake windows while the phone sleeps
  ([lull](https://github.com/masterxq/lull)), so messages arrive without keeping the phone awake.
- **Back navigation:** a system-wide back button in the navigation bar. In the adapted apps it first closes the
  topmost thing (a menu, a selection, a search) and only then goes back a page.
- **Android Auto:** the phone works as the phone side of Android Auto in the car ([linauto](https://github.com/masterxq/linauto)).
- **Dual SIM:** two SIM cards at once, with separate choices for calls and data ([how it works](dual-sim.md)).
- **Signal:** [Sigmo](https://github.com/masterxq/sigmo), a Signal client made for Plasma Mobile.
- **Telegram:** [Teleling](https://github.com/masterxq/teleling), a native Telegram client for Plasma Mobile.
- **Keyboard:** [Keyloom](https://github.com/masterxq/keyloom), an on-screen keyboard with word prediction that learns as you type and on-device dictation.
- **Charging:** a charging screen that shows the power as a speedometer ([Wattling](https://github.com/masterxq/wattling)),
  also while the phone is switched off.
- **Camera:** photos as good as with the stock firmware, partly better: [omacam](https://github.com/masterxq/omacam) uses the hardware image processor
  directly through libcamera, with multi-frame merge and phase-detect autofocus.
- **Up to date:** our adapted Debian packages follow Debian automatically every week; the patches are reapplied and
  rebuilt, and a package only changes when everything still builds.
- **120 bugs fixed** in Plasma Mobile, KWin, Mesa and the apps around them: [list by component](fixes.md).

## Concepts

Ideas for problems of today's Linux phones, one short page each: [concepts](concepts.md).

## Roadmap

The phone is used every day. Whatever is missing goes on the list, whatever behaves oddly gets fixed, until it all
works smoothly.

🟢 nice to use every day · 🟡 works with some effort · 🔴 not usable · ⚪ not tested

| Area | State | Notes |
|---|---|---|
| Drivers for one device (Moto G60s) | 🟢 | [driver state](devices/moto-g60s.md) |
| Mobile data | 🟢 | |
| Wi-Fi | 🟢 | |
| Standby time | 🟢 | up to 17 days, optimized with [lull](https://github.com/masterxq/lull) |
| Charging | 🟢 | up to 3 A, USB-PD 9 V, also with the phone switched off; charging screen [Wattling](https://github.com/masterxq/wattling) |
| Calls | 🟢 | on the phone, with a headset or in the car with [linauto](https://github.com/masterxq/linauto); no VoLTE yet |
| SMS | 🟢 | patched Spacebar, also in the car with [linauto](https://github.com/masterxq/linauto) |
| GPU and games | 🟢 | Vulkan 1.3 (PanVK), OpenGL ES 3.1 |
| Camera | 🟢 | good hardware support with the image processor (ISP); partly better than stock |
| Signal | 🟢 | [Sigmo](https://github.com/masterxq/sigmo) |
| Other messengers | 🟡 | |
| Telegram | 🟢 | [Teleling](https://github.com/masterxq/teleling) |
| WhatsApp | – | not planned |
| App navigation | 🟡 | |
| Use in the car | 🟢 | Android Auto with [linauto](https://github.com/masterxq/linauto), in compatible cars |
| Videos | 🟢 | hardware video decoder, also in the browser; the standard video player is usable |
| Music | 🟡 | proof of concept in non-free |
| Browser | 🟢 | Firefox adapted for phones |
| Mail | 🟢 | [Postling](https://github.com/masterxq/postling) |
| Calendar | 🟡 | standard Linux app |
| Navigation | 🟡 | standard Linux app; weak traffic data without a large provider such as Google |
| App store | 🟡 | Discover over apt: does not tell apps made for phones from desktop apps; our package repository has no app metadata (icons, descriptions) yet |
| Easy installer | 🟡 | [tuxling-installer](https://github.com/masterxq/tuxling-installer); some calibration data still missing |
| Online banking | 🟡 | proof of concept, not published |

"Standard Linux app" means the program as Debian ships it: it works, but it was made for the desktop and is
tiresome to use on a phone.

## Parts

- Kernel: [masterxq/linux](https://github.com/masterxq/linux)
- Mesa with PanVK fixes: [masterxq/mesa-lisbon](https://github.com/masterxq/mesa-lisbon)
- Packages: [codeberg.org/tuxling](https://codeberg.org/tuxling)

Developed with heavy AI assistance.

## License

Logo and images: CC-BY-SA-4.0.
