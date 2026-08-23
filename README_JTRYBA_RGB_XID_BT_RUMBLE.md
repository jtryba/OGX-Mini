# OGX-Mini RGB + XID + Bluetooth Rumble Fork

Hardware-tested OGX-Mini v1.0.0a3 fork build for Pico W and Pico 2 W.

## Added / fixed

- GP21 WS2812 RGB LED support for Pico W and Pico 2 W.
- OG Xbox dashboard/XID runtime reliability fixes.
- Stateful Bluetooth rumble translation for PS4/DualShock 4 and Xbox One / Xbox Elite controllers.
- Corrected Bluetooth rumble motor mapping for DS4 and Xbox One controllers.
- Preserve-nonzero scaling for tiny original-Xbox XID rumble commands.
- Low-end Bluetooth rumble floor so weak nonzero rumble survives modern controller motor startup thresholds.

## Supported release boards

- Raspberry Pi Pico W
- Raspberry Pi Pico 2 W

RGB LED signal: GP21.

Boards without the WS2812 LED may still use this firmware as long as GP21 is not used for another purpose.

## Hardware validation

- PrometheOS input: PASS
- Dashboard transition input: PASS
- Xbox One / Xbox Elite Bluetooth input after dashboard launch: PASS
- PS4/DualShock 4 Bluetooth input after dashboard launch: PASS
- Xbox One / Xbox Elite Bluetooth rumble: PASS
- PS4/DualShock 4 Bluetooth rumble: PASS
- SDL held rumble: PASS
- SDL slow trigger ramp: PASS
- Rumble stop on release: PASS
- Super Mario 64 rumble feel: PASS
- Stuck rumble: PASS, none observed

Note: PS4/DualShock 4 rumble may feel weaker than Xbox One / Xbox Elite rumble. Current hardware testing suggests this is controller behavior rather than a remaining translation failure.

## Release assets

Pico W:

- OGX-Mini-v1.0.0a3-PI_PICOW.uf2
- SHA256: 72F73152834AD054D587C13CA8162B691C8E990414F603AEDC4A7198422FA24A

Pico 2 W:

- OGX-Mini-v1.0.0a3-PI_PICO2W.uf2
- SHA256: 9D36D21F1880916F92119BFD8444C653C1D43A97DFEC2C277CCD4156F079A15E

## Build note

Do not stage the dirty Firmware/external/bluepad32 submodule after local builds. CMake reapplies the maintained patch from Firmware/external/patches/bluepad32_uni.diff during configuration.
