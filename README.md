![Écran d'accueil](entree.png)

# GxGeo Reloaded

**Neo Geo emulator for the Nintendo Wii, based on GxGeo (itself derived from GnGeo), with a fully redesigned interface, more comfortable play and 100% ROM compatibility.

Current version: **R25**, tested on more than 150 games.

## Screenshots

| Game selection | Configuration |
|---|---|
| ![Sélection](selection.png) | ![Configuration](configuration.png) |

| Pause menu (HOME button) | Exit screen |
|---|---|
| ![Pause](pause.png) | ![Fermeture](fermeture.png) |

## What's new compared to GxGeo

**Interface**
- Animated start and exit screens, with music
- Sorted game list with screenshot or cover shown on an animated arcade cabinet
- Game source chosen at the top of the list: SD card or USB drive (last choice remembered)
- Favorites, play counter, jump by letter, random game (hold A for 2 seconds)
- Settings pages with the description of the selected setting always visible
- Help page on every screen (B button)
- 7 languages: English, French, Spanish, Italian, German, Brazilian Portuguese, Dutch (editable text files)

**Games**
- Wider compatibility, including large games (KOF 99, Metal Slug 3 & 4…)
- `.rc` files created automatically: the zip is recognized by CRC (`games_rc.txt`), no need to rename files
- Fast loading, with a graphics cache for large games
- No more blocking error messages: a diagnostics page explains each problem and what to do
- Game info editor (name, publisher, year, genre)

**Display**
- 240p video mode, picture format (auto, 4:3, 16:9, stretch), smoothing, scanlines
- Width 304/320, horizontal and vertical position, zoom, brightness, anti-flicker

**Sound**
- Game volume, menu music, music volume
- 3-band equalizer (bass, midrange, treble)

**Controllers**
- GameCube controller, Wiimote, Wiimote + Nunchuk, Classic Controller
- Button mapping per controller (`conf/manettes.txt`); menus always keep the usual buttons
- USB gamepads (Xbox 360 type, or any pad described in `usbpad.txt` with the built-in wizard)
- Autofire and button macros (`conf/turbo.txt`)
- Controller test screen

**In game**
- Pause menu: save and load state (5 slots per game), game volume, autofire, PNG screenshot, return to the game list
- Optional diagnostic log (`trace.txt`) to help analyze a problem

## Installation
1. Copy the `apps` folder to the SD card or USB, then the `Gxgeo_Reloaded` folder.
2. Put the BIOS files in `Gxgeo_Reloaded/bios` and the roms (MAME zip sets) in `Gxgeo_Reloaded/roms`, on the SD card or on a USB drive (`usb:/Gxgeo_Reloaded/roms`).
3. Launch from the Homebrew Channel.

Roms and BIOS are **not included**.

## Credits
- **GxGeo Reloaded**: Stéphane Joffre
- **GxGeo**: Matt Jeffery
- **GnGeo**: Mathieu Péponas, Espinetes, Tatu Kilappa (PPC port), Ugenn
- Starscream (Neill Corlett), Generator (James Ponder), Raze (Richard Mitton), Z80 from the MAME project, YM2610 (Tatsuyuki Satoh)

## License
Derived from GxGeo & GnGeo, distributed under the **GNU GPL v2** license (see `COPYING`).
