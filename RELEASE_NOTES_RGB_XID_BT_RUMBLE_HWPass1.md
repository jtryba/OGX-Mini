# OGX-Mini v1.0.0a3 RGB + XID + Bluetooth Rumble HWPass1

Hardware-tested fork build for Pico W and Pico 2 W OGX-Mini boards.

## Highlights

- GP21 WS2812 RGB LED support.
- Dashboard/XID runtime report handling fixes.
- Stateful Bluetooth rumble translation instead of repeated timed rumble playback.
- Corrected DS4 Bluetooth motor order.
- Corrected Xbox One / Xbox Elite Bluetooth motor order.
- Preserve-nonzero scaling for tiny original-Xbox rumble commands.
- Low-end Bluetooth rumble floor for weak motor startup.

## Hardware-tested behavior

- PrometheOS input: PASS
- Dashboard transition input: PASS
- Xbox One / Xbox Elite Bluetooth rumble: PASS
- PS4/DualShock 4 Bluetooth rumble: PASS
- SDL held rumble: PASS
- SDL slow trigger ramp: PASS
- Rumble release/stop: PASS
- Super Mario 64 rumble feel: PASS
- Stuck rumble: PASS, none observed

## Assets

- OGX-Mini-v1.0.0a3-PI_PICOW.uf2
- SHA256: 72F73152834AD054D587C13CA8162B691C8E990414F603AEDC4A7198422FA24A

- OGX-Mini-v1.0.0a3-PI_PICO2W.uf2
- SHA256: 9D36D21F1880916F92119BFD8444C653C1D43A97DFEC2C277CCD4156F079A15E

PS4/DualShock 4 rumble may naturally feel weaker than Xbox One / Xbox Elite rumble.
