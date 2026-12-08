# Screen rotation

## Problem

On Linux phones a short bump is enough to turn the screen, even in the middle of a swipe. iio-sensor-proxy reads the
accelerometer every 700 ms and takes each reading at face value: if the angle of that single reading crosses the
threshold, the orientation changes, and KWin rotates the screen right away. A jolt, a swing of the hand or putting
the phone down all count as a new orientation.

## Concept

![Screen rotation: what tuxling adds](rotation.png)

The chain stays as it is: iio-sensor-proxy turns the readings into an orientation, KWin rotates the screen, the
auto-rotate switch and the rotation button of Plasma Mobile work as before. tuxling adds three things:

- **A filter in iio-sensor-proxy.** It reads the sensor at 10 Hz and smooths the readings. It reports no new
  orientation while the phone is bumped or shaken, lies flat or tilted far back, is being picked up or put down, or is
  held overhead. A dead zone of 45° lies between two orientations, and a new orientation must hold for a moment.
- **Touch as an input for KWin.** While a finger is on the screen, and for 500 ms after the last touch, the screen
  does not rotate.
- **No readings while the screen is off.** KWin and the rotation button of Plasma Mobile let go of the sensor, so the
  sensor service stops reading it.

Together this is a filter that looks at the motion of the phone and at touch. Apps that need the real position of the
phone, such as a camera saving a photo the right way up, still read the orientation from the sensor service, and games
still get the raw values from the kernel.

## Patches

- [iio-sensor-proxy: filter the readings](https://github.com/masterxq/pocket-debs/blob/main/iio-sensor-proxy/patches/0001-orientation-filter-the-readings.patch)
- [KWin: no rotation while a finger is on the screen](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0015-workspace-do-not-rotate-while-a-finger-is-on-the-touch-screen.patch)
- [KWin: release the sensor while the screen is off](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0016-workspace-release-the-orientation-sensor-while-every-output-is-off.patch)
- [Plasma Mobile: read the sensor only for the rotation button](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0036-rotationplugin-orientation-sensor-only-without-auto-rotation.patch)
