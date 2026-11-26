# Pi800xl
Pi800xl is an Atari 800XL emulator developed for the Raspberry Pi Pico (RP2040) using the Arduino IDE environment (arduino-pico core).
The project integrates support for the ILI9341 SPI display, media loading from SD card (or LittleFS), PS/2 keyboard input, I2S audio output, and a dual-core architecture that runs emulation and video transfer on separate cores.

# 🚀 Features
-  Core: emulation of the 6502 CPU, ANTIC, GTIA, POKEY and PIA with 64 KB RAM, PAL (312 lines / 50 Hz) or NTSC (262 lines / 60 Hz).
-  Display: ILI9341 320×240 SPI, refreshed in dirty chunks over DMA on core1 (never blocks the emulator running on core0).
-  Storage: .xex / .com / .exe executables, .atr / .xfd disk images (SIO emulated at high level), .cas tapes (experimental) and .rom / .car / .cart / .bin cartridges (8K / 16K / XEGS banking), with .jpg previews from MicroSD.
-  Audio: 4-channel POKEY synthesis via I2S DAC (MAX98357) at 31.25 kHz; the audio stream is the master clock that keeps the emulation in real time.
-  Input: PS/2 keyboard with full Atari mapping (HELP, inverse video, console keys) plus a 5-way joystick switch with optional START / SELECT / OPTION buttons.

# 🛠️ Hardware Requirements
To build the project, you will need the following components:
- Microcontroller: Raspberry Pi Pico (RP2040).
- Display: 2.8" ILI9341 SPI (320×240) with integrated SD reader.
- Audio:
- MAX98357 I2S DAC / amplifier board.
- 3W / 4–8Ω speaker.
- Input:
- PS/2 connector for a PC keyboard to use in Basic mode and in the menus.
- Directional board with passive 5-way switch (center position = FIRE).
- (Optional) 3 buttons for START, SELECT and OPTION, duplicated by F2 / F3 / F4 on the keyboard.
- Storage: MicroSD card (or the Pico onboard flash via LittleFS).

# 🔌 Wiring
The Raspberry Pi Pico is the core of the system. Below are the detailed connections, divided by module.

## 1. ILI9341 Display & SD Card
The display and the SD card use two separate SPI buses to ensure maximum loading speed and video refresh rate.
Display pins are defined in TFT_eSPI's `User_Setup.h` (not in the sketch); the wiring below is the same used by the author's other projects.
| Component | Module Pin | Pico Pin (GPIO) | Note |
|----------|-------------|------------------|------|
| Display  | VCC         | VSYS             | Powered directly from Pico |
|          | GND         | GND              | |
|          | SDO (MISO)  | GP16             | |
|          | LED         | 3V3              | |
|          | SCK         | GP18             | |
|          | SDI (MOSI)  | GP19             | |
|          | DC          | GP21             | |
|          | RESET       | GP20             | |
|          | CS          | GP17             | |
| SD Card  | SD_CS       | GP13             | |
|          | SD_SCK      | GP10             | |
|          | SD_MOSI     | GP11             | |
|          | SD_MISO     | GP12             | |

## 2. Audio (I2S + MAX98357)
Audio is generated as a digital I2S stream: no PWM low-pass filter is needed.
| MAX98357 | Pin      | Pico Pin (GPIO) | Note |
|----------|----------|------------------|------|
|          | BCLK     | GP26             | |
|          | LRC      | GP27             | Fixed at BCLK+1 (constraint of the Pico I2S library) |
|          | DIN      | GP28             | |
|          | GAIN     | —                | Optional: output gain is also set in software (`AUDIO_GAIN`) |
|          | GND      | GND              | Common GND with the Pico |
|          | VIN      | 5V               | From USB / VSYS |
| Speaker  | OUT + / − | —               | 3W / 4–8Ω |

## 3. PS/2 Keyboard & System Buttons
The PS/2 keyboard is powered at 3.3V directly from the Pico.
| Device   | Function   | Pico Pin (GPIO) | Note |
|----------|------------|------------------|-----|
| Keyboard | PS2 CLOCK  | GP15             | |
|          | PS2 DATA   | GP14             | |
| Buttons  | START      | GP7              | Optional, duplicated by F2 |
|          | SELECT     | GP0              | Optional, duplicated by F3 |
|          | OPTION     | GP1              | Optional, duplicated by F4 |

Console buttons close the contact to GND (internal pull-ups) and are optional: set the pin to -1 in `config.h` to disable them.

## 4. Joystick
The directional switch is passive: each contact closes to GND and uses internal pull-ups. The center position is FIRE.
| GPIO | Function |
|------|----------|
| GP2  | UP       |
| GP3  | DOWN     |
| GP4  | LEFT     |
| GP5  | RIGHT    |
| GP6  | FIRE     |

In menus and in the game browser the joystick is merged with the keyboard (arrow keys, Enter, Space).

# 📝 Technical Notes
- Power:
Pico powered via USB.
Display uses VSYS (5V required for the SD reader).
MAX98357 must be powered from 5V with a common GND to avoid noise.
PS/2 keyboard must support 3.3V, otherwise use voltage dividers.
- Video pipeline:
The emulator renders into an 8-bit framebuffer (Atari hue + luminance byte), converted to RGB565 with a YIQ-generated NTSC palette.
The screen is updated in 8-line chunks over DMA, sending only the chunks that changed since the previous frame (core1).
- SIO:
There is no bit-level serial emulation: the OS entry point SIOV ($E459) is intercepted, so disks and tapes are emulated at high level and boot is fast even with no media mounted.
- Disks:
ATR sectors of 128 or 256 bytes are supported, with an LRU sector cache.
ATR images are writable on SD card only; on LittleFS they stay read-only.
- Cartridges:
8 KB window at $8000–$BFFF with bank switching through the $D5xx page.
Supported mappers: STD 8K, STD 16K, XEGS 32K–1MB (large carts use a small pool of 8 KB banks loaded on demand).
Other mappers (OSS, Williams, Diamond, SDX, ...) are rejected.
- Diagnostics:
With `ATARI_DEBUG = 1` the serial console (115200 baud) prints once per second the emulated/drawn frames per second, core0 load (100% = not keeping up) and TFT transfer timings.
Commands can also be typed in the serial monitor: `ls | load <path> | status | unload`.

# 📂 Software Setup
The project is developed for Arduino IDE using the RP2040 core (arduino-pico by Earle Philhower).

## Required Libraries
Make sure you have installed:
- TFT_eSPI (configured for ILI9341 on Pico, DMA enabled)
- TJpg_Decoder (for game previews)
- SD and LittleFS
- I2S (bundled with the arduino-pico core)

## Required ROMs (not included)
The Atari 800XL OS and BASIC ROMs are copyrighted, so they are **not** included in the repository: paste your own dumps into `roms.h`.
- `boot0`: OS 800XL, 16384 bytes → $C000–$FFFF (self-test included at offset $1000)
- `boot1`: Atari BASIC, 8192 bytes → $A000–$BFFF
ROMs live in flash (XIP); setting `ATARI_ROM_IN_RAM = 1` in `config.h` copies them to SRAM (+24 KB) for extra speed, if you have RAM to spare.

## Supported Media Formats
| Extension | Type | Behavior |
|-----------|------|----------|
| .xex .com .exe | DOS binary executables | Loaded into emulated RAM and launched (INIT/RUN) |
| .atr .xfd | Disk images (D1:) | Boot from disk via intercepted SIOV, LRU sector cache, writable on SD |
| .cas | Cassette images (FUJI) | Experimental: boots like a real tape (START forced) |
| .rom .car .cart .bin | Cartridges | $8000–$BFFF window, bank switching at $D5xx (STD 8K/16K, XEGS 32K–1MB) |

## SD Card Structure
The game browser looks for files inside `/Pi800xl/games`, the F9/F10 keys browse `/atari`.
Organize your SD card like this:
```
Pi800xl/
├─ games/
│   ├─ mygame.xex
│   ├─ mygame.jpg
│   └─ noImage.jpg
...
atari/
├─ disk1.atr
└─ cart1.car
```
Images must be 200x150px jpg, no progressive format.
The alphabetical list can hold up to 200 entries (`MAX_SORTED_GAMES`).

## Using LittleFS Instead of a Physical SD Card
Instead of using a physical SD card, you can store the `Pi800xl` folder directly inside the Pico's onboard flash memory.
The repository already includes a starting point (`data/Pi800xl/games/noImage.jpg`): add your games and previews under `data/Pi800xl/games`, then use the LittleFS Upload Tool for Arduino IDE, which uploads the contents of your local `/data` folder into the Pico's flash filesystem.
Note: ATR disk writes are disabled on LittleFS.
Official documentation:
Arduino-Pico LittleFS guide:
https://arduino-pico.readthedocs.io/en/latest/filesystems.html
LittleFS Upload Tool (arduino-littlefs-upload):
https://github.com/earlephilhower/arduino-littlefs-upload

# 🎮 Usage
1. **Startup**: On boot, the main menu appears with the Pi800 logo and two entries:
**START BASIC**: cold-boots the machine into Atari BASIC (any mounted media is unloaded first).
**GAMES BROWSER**: opens the file browser.
2. **Game Browser**: media files are listed alphabetically with a type tag (XEX / DISK / TAPE / CART), a preview image and an n/total counter.
Navigation: LEFT/RIGHT = previous/next, DOWN = +10 entries, UP = back to menu, FIRE = load and run the selected media.
If mounting fails, "LOAD ERROR!" is shown in red.
3. **In emulation** (keyboard shortcuts):
| Key | Function |
|-----|----------|
| F2 / F3 / F4 | START / SELECT / OPTION (console keys) |
| F5 | Warm reset (Shift+F5 = cold start) |
| F7, Pause or Print | BREAK |
| F9 / F10 | Next / previous media in `/atari` |
| F11 | Unmount media and restart to BASIC |
| F12 | Back to the main menu |
| Arrow keys | Atari cursor keys (emulated as the CTRL + - / = / + / * combos) |
| \` or F6 | HELP |
| Alt or F8 | Atari key (inverse video) |
| Del | Backspace |
4. **Return to menu**: F12, or hold START+SELECT together for ~1 second (handy with the joystick only).
5. **Auto-load** (optional): uncomment `ATARI_AUTOLOAD` in `config.h` to load a fixed file at boot.

# ⚡ Performance & Overclock
To achieve acceptable emulation speed, the Raspberry Pi Pico is pushed beyond its factory specifications.
In `config.h`:
```
#define PICO_CLOCK_KHZ    300000   // Overclock to 300 MHz (0 = use the Arduino Tools menu)
#define PICO_VREG_VOLTAGE VREG_VOLTAGE_1_30   // 1.30 V required above ~280 MHz
```
The peripheral clock is also attached to clk_sys (`PICO_PERI_FROM_SYS`): by default clk_peri stays at 48 MHz, which would limit the display SPI bus to 24 MHz.
This setup allows:
- Display SPI well above the 24 MHz default limit
- Real-time processing of 6502 / ANTIC / GTIA cycles and POKEY audio at PAL rates
- I2S output at 31.25 kHz: the blocking audio write is the master clock of the emulation, so video and sound stay in sync and the serial report shows the CPU headroom
You may still notice slowdowns in the heaviest software: if the reported core0 load reaches 100%, emulation is no longer keeping up (compare emulated/s vs drawn/s in the serial report).

# ⚠️ Disclaimer
This project is provided "as is", for hobby and experimental use.
Overclock: 300 MHz at 1.30 V may reduce microcontroller lifespan or cause thermal instability.
Hardware: The author is not responsible for damage to components (Pico, display, DAC, speaker), overheating, or malfunctions caused by incorrect wiring or use of the provided software.
ROMs: The Atari 800XL OS and BASIC ROMs are proprietary; you must dump them from your own hardware and use them at your own responsibility.
Risks: Any hardware or software modification is performed at the user's own risk.

# 📜 License & Credits
**Author**: Ivan Vettori *ivanvddr*
**License**: GNU GPL v3.0
Menu, browser and loader structure are shared with the author's other emulators (Pi64, PiSMS).
Thanks to the authors of TFT_eSPI, TJpg_Decoder and the arduino-pico core.

