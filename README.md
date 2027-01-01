<img src="icone.png" width="96" alt="GBL Coach icon">

# GBL Coach

Android app that shows over Pokémon GO during the GO Battle League: the rival's moves, their estimated energy and when to throw your charged move. It also shows the PvP rank of a Pokémon's IVs on the appraisal screen.

Formerly GBL Companion.

**[Download the latest version](../../releases/latest)**

<img src="exemplo.png" width="420" alt="The rival's charged moves with fast move counts, and both fast moves joined by the timing line">

## How to read it

- **Circle:** charged move. `4/5` means 4 of the 5 fast moves it needs.
- **Diamond:** fast move, with its number of turns.
- **Solid border:** confirmed move. **Dashed, with "?":** likely move.
- **1.6× in red, 0.63× in blue:** the move does more or less damage because of types.
- **Bar around your charged move:** how much of the rival's remaining HP it takes. Outlined burst: may knock out, depending on IVs. Solid burst: knocks out, if you charge it well and the rival doesn't shield.
- **Line between the diamonds:** shows up when there is a better moment to throw the charged move. The ✓ marks it.

Likely moves come from the PvPoke rankings. Estimates can be wrong.

## Install

Needs Android 10 or newer on a 64-bit (arm64) device.

1. Download the `.apk` file and open it. Android asks you to allow installs from that source.
2. Open GBL Coach, tap **Start** and allow it to show over other apps.
3. Tap **Start** again and accept the screen capture. The game opens next.

New versions show up as an update button inside the app. Portuguese is available in **Settings > Language**.

## Privacy

The screen is read only on the device and nothing from it is sent. The app doesn't read the game's network traffic or tap anything for you. The internet is used only to look for and download new versions.

Battle logs are off by default. When on, they keep the battle's text on the device and, if an HP bar can't be read, images of it.

## Notice

Unofficial fan app, not affiliated with Niantic, Scopely, Nintendo or The Pokémon Company. Trademarks belong to their owners. Using third-party apps may go against the game's rules: use at your own risk.

## Credits

- Pokémon, move and ranking data: [PvPoke](https://pvpoke.com), MIT License, Copyright (c) 2019 pvpoke. The license text is in the app, under **Settings > About**.
- Type symbols: [duiker101/pokemon-type-svg-icons](https://github.com/duiker101/pokemon-type-svg-icons).
- Text recognition: Google ML Kit.
- Font: Lato, SIL Open Font License.
