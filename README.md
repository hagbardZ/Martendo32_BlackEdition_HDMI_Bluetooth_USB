# Martendo32

Kicad files for Martendo32.
An ESP32-P4 based Retro Game console for retro-go.

## Specifications

- **Microcontrollers:** 3 modules / 7 CPU cores
  - **ESP32-P4** (Waveshare WT0132P4-A1-N16R32) — dual-core 32-bit RISC-V HP @ 400 MHz + single-core LP @ 40 MHz; 16 MB NOR flash, 32 MB PSRAM, 768 KB HP L2MEM, 32 KB LP SRAM; JPEG/ISP/PPA, H.264 encoder, MIPI-DSI/CSI, USB 2.0 HS.
  - **ESP32-WROOM-32** — dual-core Xtensa LX6 @ 240 MHz, 520 KB SRAM, 4 MB flash; 802.11 b/g/n Wi-Fi and Bluetooth Classic/BLE. Runs Bluetooth audio firmware: I2S audio in → Bluetooth audio out to a headset/speaker.
  - **Waveshare RP2350-Tiny** — dual-core Arm Cortex-M33 (or RISC-V Hazard3) @ 150 MHz, 520 KB SRAM (HDMI interface).
- **Display:** 2.8" ST7789V, 18-pin connector (SPI).
  - **Manufacturer:** UICPAL.
  - **Connection:** FPC or welding.
  - **Resolution:** 320 x 240.
  - **Panel:** IPS or TFT.
- **Video out:** HDMI via RP2350 and mini-HDMI connector.
- **Audio:** I2S audio with NS4168 2.5 W class-D mono amplifier and switched 2.5 mm jack.
- **Storage:** microSD (TF-01A) socket.
- **USB host:** USB-A jack (J8) for plugging in a USB stick (mass storage device) to play MP3 files. Also supports a USB hub and up to two USB gamepads / joysticks.
- **Controls:** 2 optional analog thumbsticks (Adafruit 2765), 12 buttons, volume wheel, boot/reset/pair switches.
- **Power:** USB-C input, TP4056 Li-ion charger, TPS61040 boost, AP2112K-3.3 LDO, battery connector.
- **PCB:** 2 copper layers; 1.2mm thick, 141 components (production BOM).
- **3D printing:** printable files are in [`3D_Files/`](3D_Files/).

## Retro-Go

Martendo32 runs [retro-go](https://github.com/hagbardZ/retro-go), an optimized retro-gaming firmware for ESP32-based devices with a launcher, save states, cover art, and more.

### Available emulators and apps

- **Nintendo:** NES, SNES, Gameboy, Gameboy Color, Game & Watch, Gameboy Advance
- **Sega:** SG-1000, Master System, Mega Drive / Genesis, Game Gear
- **Coleco:** Colecovision
- **NEC:** PC Engine
- **Atari:** Lynx, Atari 2600
- **Others:** DOOM (including mods), Commodore 64, Commodore Amiga, Duke Nukem 3D, Quake, MSX, Tomb Raider, Super Mario 64, Outrun, Classicube, Open Tyrian, Playstation, Mario Kart 64, Quake 2, MP3 Player, Celeste

## License

Licensed under the GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE).

![Martendo Black complete render](DOCS/Martendo_Black_complet_render.png)

![Martendo32 Black Edition CAD](DOCS/Martendo32_BlackEdition_CAD.png)

![Martendo32 Black Edition CAD transparent](DOCS/Martendo32_BlackEdition_CAD_transparent.png)

![Martendo32 rendering TOP](DOCS/Martendo32_rendering_TOP.png)

![Martendo32 rendering BOT](DOCS/Martendo32_rendering_BOT.png)

![PCBA 1](DOCS/pcba1.jpg)

![PCBA 2](DOCS/pcba2.jpg)

![PCBA 3](DOCS/pcba3.jpg)

![PCBA 4](DOCS/pcba4.jpg)

![PCBA 5](DOCS/pcba5.jpg)

![PCBA 6](DOCS/pcba6.jpg)

![PCBA 7](DOCS/pcba7.jpg)

![PCBA 8](DOCS/pcba8.jpg)
