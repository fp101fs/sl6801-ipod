# iPod SL (`v2.5`) for SL6801 MP3 Player

Custom **60 FPS iPod *SL*** firmware for the *Smartlink SL6801* player.

tl;dr - For quick install, go here: [iPod SL Quick Setup](https://fp101fs.github.io/sl6801-ipod/))

**[Try the Live Interactive WebAssembly Demo & Flasher →](https://fp101fs.github.io/sl6801-ipod/)**

### iPod *SL* Demo (Actual)

https://github.com/user-attachments/assets/adeb2177-676e-4930-a5d6-ce77f8baf884

### iPod *SL* Demo (Screen recording)

https://github.com/user-attachments/assets/bd0a3d29-6547-45a0-a65a-7719ba6d9e52

### Screenshots

| Main Menu (Actual) | Now Playing (Actual) |
| :---: | :---: |
| ![Main Menu](assets/screenshots/music_menu.png) | ![Now Playing](assets/screenshots/now_playing.png) |

*Captured directly on real SL6801 hardware (`240×320`) via the built-in microSD screenshot/recorder hook.*

Includes reverse-engineering notes, flash tools, touch fixes, and an interactive LVGL 8.3 WebAssembly demo.

---

## How to Install

For quick install, go here: [iPod SL Quick Setup](https://fp101fs.github.io/sl6801-ipod/))


## What It Does

- **60 FPS UI**: <mark>Replaces all 5 music screens</mark> with an iPod shell.
- **Click Wheel**: Smooth polar touch scrolling with press glows and soft click audio (muted while Bluetooth earbuds are connected).
- **Fluid Animations**: Smooth `180 ms` slide transitions and `115 ms` highlight glides.
- **iPod Menu**: Root `iPod` menu with **Music**, **Settings**, and **Shuffle Songs**.
- **Now Playing**: 3D-tilted album art, glass sheen, and glossy Aqua progress bar.
- **Favorites Heart**: Tap the album art to add/remove the track from stock Favorites.
- **Thumbs Down**: On Now Playing, hold the Click Wheel center button to block a track; it is skipped from then on (list on the microSD card, clear it in Settings → Clear Thumbs Down).
- **Dark Mode**: Settings → Dark Mode turns the screen black with bright text and swaps in a charcoal Click Wheel. On by default; toggles live.
- **Brightness & Backlight**: Settings → Brightness cycles 20–100 %, and Settings → Backlight cycles the screen-off timer through 10, 20, 30, 60 and 100 sec, then Always On. Both use the stock firmware's own setters, so they are saved and the stock Settings pages stay in sync.
- **Up Next**: `Next: <title>` line under the title, accurate in repeat, repeat-one, and shuffle.
- **Body Colors**: Seven shell colors (Settings → Body Color), each with a matching accent.
- **Apple Boot Logo**: Replaces the stock splash with a centered `55×68` logo.
- **Better Touch**: Lowers `CST726` touch threshold for lighter finger taps.
- **Stable FLAC Playback**: Clean audio-device handoff prevents FLAC playback crashes.

## Supported Hardware

- **SoC**: Smartlink **SL6801** dual-core ARM Cortex-M4F.
- **Stock Firmware**: `yp3_2.0.43` (`HLKJ` header, 2 MB Puya SPI NOR flash).
- **Display**: `240×320` RGB565 ST7789S TFT LCD.
- **Touch**: `CST726` capacitive touch on I2C bus 0 (`0x38`).
- **Audio & Storage**: Speaker, 3.5 mm jack, Bluetooth Classic, FM radio, microSD.

## Quick Start

tl;dr - For quick install, go here: [iPod SL Quick Setup](https://fp101fs.github.io/sl6801-ipod/))

<u>Back up your stock firmware</u> before flashing anything.

### 1. Enter Bootloader Mode (`301a:2800`)
1. Power the player completely **off**.
2. Hold **VOLUME UP** only.
3. Plug in USB-C while still holding **VOLUME UP**.

### 2. Flash or Restore
```bash
# Flash full iPod Classic firmware (recommended)
sudo ./scripts/flash_ipod.sh

# Flash touch sensitivity patch only
sudo ./scripts/flash_sensitive.sh

# Restore untouched stock firmware
sudo ./scripts/flash_restore.sh
```

### 3. Power On After Flashing
1. Unplug the USB-C cable.
2. Hold **Power** for *10 seconds*, then release.
3. Hold **Power** for *3 seconds* to boot.

## Rebuild From Source

```bash
.venv/bin/python ipod/build_ipod.py
```

Uses `ziglang` to compile Cortex-M4F Thumb-2 code into `firmware/sl6801_ipod.bin`.

## Credits

- **USB Flasher**: [`ilyakurdyukov/smartlink_flash`](https://github.com/ilyakurdyukov/smartlink_flash)
- **SL6801 SDK & Tools**: [`dbrant/SL6801_player`](https://github.com/dbrant/SL6801_player)
- **Community Reference**: [`zeroproj/OpenPod`](https://github.com/zeroproj/OpenPod)

---

## LLM Context

<u>Machine-readable summary for AI coding assistants.</u>

### Architecture
- **CPU0**: Runs FreeRTOS, audio decoding, FatFS, Bluetooth, and custom `ClickTask`.
- **CPU1**: Runs the LVGL 8.3 UI loop at 60 FPS.
- **XIP Mapping**: 2 MB SPI NOR flash maps to `0x00C00000 + offset`.
- **Unbrickable ROM**: USB DFU bootloader (`301a:2800`) lives in mask ROM.

### Flash Layout (`yp3_2.0.43`)
- `0x000000` (`0x00C8EC`): Stage-2 `HLKJ` bootloader.
- `0x00D000` (`0x001000`): Partition table (`FIRM`, `TONE`, `PSMP`).
- `0x00E000` (`0x1EA8F0`): `FIRM` partition (FreeRTOS + LVGL 8.3).
- `0x018A8E` (`0x0209E2`, 130 KB): Free flash cave for custom code (`0x00C19000`).
- `0x037000`: Custom `55×68` Apple boot splash (`4.7 KB`, end of the cave; code may use `0x019000..0x037000`).
- `0x1F9000` / `0x1FC000`: `TONE` audio and `PSMP` NV settings.
- **Checksum**: CRC-16/CCITT-FALSE (`poly=0x1021`, `init=0xFFFF`). `v2.5` `FIRM` CRC16 is `0x9934`.

### Key Patches & Symbols
- **Touch Open (`0x1BD560`)**: Writes `CST726` I2C `0x38` reg `0x80 = 0x10`.
- **Touch Wake (`0x1BD5EC`)**: Re-applies `reg 0x80 = 0x10` on screen wake.
- **Scroll Limit (`0x1ADC94`)**: Raises LVGL `scroll_limit` from `10` px to `20` px.
- **Click Audio Hook**: Hooks `fw_watchdog_setup` (`0x00D4E866`) to launch CPU0 `ClickTask`.
- **FLAC Fix**: Lock-free `CLICK_STOP_MAGIC` to `CLICK_IDLE_MAGIC` closes `/dev/audio0` cleanly.
- **Now Playing Presenter Hook**: `BL` at `0x00D688DA` (`0x00D6073C` -> `hook_page4_process`) answers the custom `Next:` query (`type 5`, `sub 0x40`) on CPU0.
- **Shuffle Plan Hook**: Forward-skip shuffle picks (`BL` to `0x00D98014` at `0x00D9920A`, `0x00D99A70`, `0x00D9A73E`, `0x00D9ADDA`) -> `hook_shuffle_next`, so the planned `Next:` track is the one that plays.
- **Heap Guards**: `ClickTask` stack trimmed (`0x280` words). `lv_mem_monitor` (`0x00DAF480`) guards CPU1 heap.

### Key Files
- `ipod/ipod_ui.c`: 60 FPS iPod UI (selectable body color), polar wheel, and `ClickTask`.
- `ipod/fw_240x320.h`: Verified LVGL 8.3, ROM math, and OS symbol addresses.
- `ipod/ipod.ld`: Linker script targeting `0x00C19000` (128 KB cave).
- `ipod/gen_assets.py`: Generates Click Wheel, 3D album art, sprites, and PCM audio.
- `ipod/build_ipod.py`: End-to-end Zig build, binary patch, and CRC16 script.
- `firmware/`: Stock backup, touch-only build, and `sl6801_ipod.bin` (`v2.5`).
- `scripts/`: `flash_ipod.sh`, `flash_sensitive.sh`, `flash_restore.sh`, `patch_sensitivity.py`.
- `smartlink_flash/`: macOS-built `smtlink_dump` USB bootloader utility.

### Build & Inspect Commands
- **Rebuild**: `.venv/bin/python ipod/build_ipod.py`
- **Inspect Flash**: `python3 reference/SL6801_player/tools/slfw.py firmware/sl6801_backup.bin info`
- **Dump Flash**: `sudo ./smartlink_flash/smtlink_dump init read_flash 0 2M firmware/sl6801_backup.bin`

### How to vibe-code with SL6801:
- Put SL6801 into bootloader mode:
    - Hold VOLUME UP physical button
    - Then plug in USB C with VOLUME UP held
    - Wait a few seconds
    - Then release the VOLUME UP button
    - *** The screen will NOT display anything at all during the entire "go-into-bootloader-mode" process - absolutely nothing - this is normal.
    - Important:  If you see the splash screen ("welcome"), you are NOT in bootloader mode!  
- Tell your LLM (ex: Claude) to access the SL6801 connected via USB C
- Tell your LLM to change something / add something, and tell the LLM when it's done to give you the CLI command to flash the modified firmware
- Open a new Terminal window and run the command your LLM told you.. a few seconds later (5-10s), the firmware is flashed!
- Unplug USB C cable
- Hold down the power button for 10 seconds (the screen will NOT turn on at this time - this is to take SL6801 out of bootloader mode) and release it fully.
- Then hold down the power button AGAIN for 3 seconds (SL6801 should power up almost instantly when you do this.. you can release power button when you see the welcome/splash screen.)

---

## Recent Changes (`v2.5`)

- **Thumbs Down on the center button**: Holding the Click Wheel center button on Now Playing (LVGL `LV_EVENT_LONG_PRESSED` on the wheel touch catcher) now gives a thumbs down. Its release is swallowed so it doesn't also open Music Settings. Long-pressing the album art no longer does anything; tapping it still toggles Favorite.
- **Dark Mode**: **Settings → Dark Mode: On/Off**. All screen colors are in one `SCREEN_THEMES[2]` table in `ipod_ui.c`, and `apply_screen_theme()` applies them to the open page when you toggle, and to every page as it's built. Dark mode changes the LCD, header, battery, list rows, scrollbar, Now Playing text, progress-bar groove (RAM palette) and the `Next:` accent (lifted 55% toward white). It also swaps in baked dark variants of the Click Wheel (`gen/clickwheel_dark.h`), the default cover on black (`gen/album_dark.h`), and the header icons and hearts (`*_dk` sprites). Stored as bit 15 of the prefs word at `0x00800024` (`0xB0D70000 | dark << 15 | view << 8 | color`). Dark is the default (also after a reboot).
- **Brightness & Backlight**: **Settings → Brightness** (20/40/60/80/100 %) and **Settings → Backlight** (10/20/30/60/100 sec, Always On). The rows read the stock config at `0x008285C0` (`+2` brightness %, `+3` auto-off on, `+4` delay in seconds) and send custom Music menu msgs (sub `0x100 | pct`, `0x200 | sec`, `0` = Always On). CPU0's page 2 hook calls the stock setters `0x00D67F80` (brightness), `0x00D68020` (delay) and `0x00D67FD0` (auto-off), which apply the change and save the config.
- **Bigger code budget**: The boot splash moved from `0x028000` to `0x037000` at the end of the free cave, so code can use `0x019000..0x037000` (120 KB, now ~87 KB).

## Earlier Changes (`v2.4`)

- **Thumbs Down**: Long-pressing the album-art cover blocks the current track (custom Now Playing msg `view_send_msg(4, 5, 0x41, 4)`) and skips to the next one. CPU0 stores FNV-1a hashes of blocked track names in `0:\ipod_thumbs_down.bin` (up to 256) and loads them into the shared struct at `0x00800028`. Blocked tracks are skipped automatically while Now Playing is open, left out of planned shuffle picks, and passed over by the `Next:` line. **Settings → Clear Thumbs Down (N)** deletes the list (custom Music menu msg sub `7`). Adds FatFs `f_read` (`0x00DCDF80`) and `f_unlink` (`0x00DCEA52`), located from the reference SDK's identical FatFs layout.

## Earlier Changes (`v2.3`)

- **Root iPod Menu**: Page 2 now opens on an `iPod` menu (**Music**, **Settings**, **Shuffle Songs**). **Music** is the stock list (All songs, Last played, Artists, Albums, Favorites, Music folder); **Settings** holds Body Color, Dark Mode and Clear Thumbs Down. MENU/Back moves Music/Settings -> iPod -> exit with the same `180 ms` slide. The current sub-menu is kept in the prefs word at `0x00800024` (`0xB0D70000 | view << 8 | color`).
- **Favorites Heart**: Tapping the skewed album-art cover sends the stock Now Playing favorite toggle (`view_send_msg(4, 5, 6, 4)` -> `0x00D55ECC`), which sets the track's "like" flag in the SD media DB (`0:\DBROOT`). A heart on the cover's bottom-right corner shows filled/outline from the music manager flag (`0x0081BE18 + 0x14`), refreshed per track by `0x00D55BFC`.
- **Next Track Line**: `Next: <title>` in a per-theme accent color under the scrolling title. CPU0 mirrors the player's forward-skip rule (repeat all -> next in order, repeat one -> same track, shuffle -> pre-planned pick) and reads the name with `0x00D559B4`. Shared via a CPU0-allocated struct at reserved slot `0x00800028`. Hidden when there is no next track.
- **Quieter Click**: Click PCM peak lowered to 70% (`7750` -> `5425`).
- **Bluetooth Click Mute**: Earbud audio comes from the player's own A2DP/SBC output, not `/dev/audio0`, so the click can't be routed there; `ClickTask` stays silent while the A2DP source stream handle (`0x0081BDBC`) is open.

## Earlier Changes (`Body Color`)

- **Body Color Menu Item**: Added `Body Color: <name>` to the iPod menu (now under **Settings**). Selecting it cycles the shell color live: Black (default), Silver, Blue, Green, Pink, Red, Gold. The choice is held in reserved RAM slot `0x00800024` (survives page changes, resets to Black on reboot).
- **Neutral Click Wheel**: The wheel's center button and outer shadow are now neutral silver/charcoal so they suit every body color.

## Earlier Changes (`Shuffle Songs`)

- **Shuffle Songs Menu Item**: Added `Shuffle Songs` as the first item in the iPod Music menu (`page 2`), with 7-item scrolling so all 6 stock items remain accessible.
- **Instant iPod-UI Shuffle Playback**: Hooked `page2_process` (`BL` at `0x00D688CE` -> `hook_page2_process`) to intercept custom `sub_id = 6`, load All Songs, enable Shuffle play mode (`loop_mode = 1`), pick a random track via `rom_tick_count()`, start playback immediately from `0:00`, and open `page 4` (iPod Now Playing UI). Updated `FIRM` CRC16: `0x6B39`.
- **Note**: This code change reverted the homescreen to the stock homescreen.
