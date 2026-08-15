# OGX-Mini RGB LED update

This update enables the existing WS2812/NeoPixel RGB LED backend for the Pico-family OGX-Mini boards.

## Hardware target

The supplied Pico and Pico 2 W OGX schematics show one `WS2812B-MINI-V3/W` RGB LED:

- `VDD` connected to `+5V`
- `VSS` connected to `GND`
- `DIN` connected through `R3` (`27 ohm`) to `GP21`
- `C1` (`100 nF`) decoupling from `+5V` to `GND`

## Firmware behavior

The firmware now defines `RGB_PXL_PIN` as GPIO `21` and enables `CONFIG_EN_RGB` / `EN_RGB` for:

- `PI_PICO`
- `PI_PICO2`
- `PI_PICOW`
- `PI_PICO2W`

The existing board LED status call drives the RGB LED too:

- startup / no host: red
- connected / active status: green

Pico W / Pico 2 W still use the CYW43 onboard LED path; this update adds the external WS2812 status LED alongside it.

## Files changed

Copy these files over the matching files in the repository:

- `Firmware/RP2040/CMakeLists.txt`
- `Firmware/RP2040/src/Board/Config.h`

## Example build commands

From `Firmware/RP2040`:

```powershell
cmake -S . -B build-pico-rgb -G Ninja -DCMAKE_BUILD_TYPE=Release -DOGXM_BOARD=PI_PICO -DMAX_GAMEPADS=1
cmake --build build-pico-rgb
```

```powershell
cmake -S . -B build-pico2w-rgb -G Ninja -DCMAKE_BUILD_TYPE=Release -DOGXM_BOARD=PI_PICO2W -DMAX_GAMEPADS=1
cmake --build build-pico2w-rgb
```

If you reuse an existing build directory that was configured for another board, delete it first or use a new build directory.

## Notes on implementation scope and validation

This is mostly a board enablement/config change, not a new feature implementation. The OGX-Mini firmware already had the WS2812/NeoPixel PIO backend and RGB status abstraction; this update enables that existing path for the Pico-family board configs and maps the LED data pin to `GP21`.

The remaining item to validate is electrical margin on real hardware. A 5V-powered WS2812 often works from a 3.3V Pico GPIO data signal, but it can be marginal depending on the LED batch and the actual power rail. Since the schematic is already designed this way, test it first before changing the hardware. If the LED flickers, shows incorrect colors, or fails to latch colors reliably, the likely fix is hardware-side rather than firmware-side: level shift the data line or revisit the LED VDD arrangement.
