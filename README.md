<h1 align="center">Galaxy on Fire 3D · Android</h1>

<p align="center">
  The classic iPhone space shooter, running natively on Android phones, tablets and Android TV.
</p>

<p align="center">
  <a href="https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536"><img src="https://img.shields.io/badge/Discord-The%20Kaamo%20Club-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/Alberwood/gof3d-android/releases"><img src="https://img.shields.io/github/downloads/Alberwood/gof3d-android/total?color=brightgreen" alt="Downloads"></a>
  <a href="https://github.com/Alberwood/gof3d-android/releases/latest"><img src="https://img.shields.io/github/v/release/Alberwood/gof3d-android" alt="Release"></a>
</p>

<p align="center">
  <b><a href="https://github.com/Alberwood/gof3d-android/releases/latest">⬇ Download the latest release</a></b>
</p>

> 🇧🇷 Versão em português: [LEIAME.md](LEIAME.md)

About
----------------

**Galaxy on Fire 3D** was released by FISHLABS for iPhone and iPod touch. This project is a **loader**: an Android app
that runs the original iOS version of the game (1.1.5 or 1.1.6) on your device, in fullscreen, with sound, music, saves,
touch controls and physical controllers.

**The APK does not contain the game.** You need your own, legally obtained copy of the game's iOS file (`.ipa`, see
[Installation](#installation)).

Features
----------------

### Gameplay
- The whole game, from the menus and the Hangar to all 13 missions, on iOS versions **1.1.5** and **1.1.6**.
- Fullscreen 3D at your screen's native resolution, with the flight controls, radar and weapon panel moved to the screen edges.
- Progress saved on the device.

### Controls
- The game's own touch controls, adapted to wide screens (stick, turbo, a larger fire button, weapon panel, pause).
- Bluetooth/USB controllers, switched on automatically when you connect one. Tested with the Zeebo Z-Dragon and Z-Pad ZP-150,
  the Nintendo Switch Pro Controller and generic controllers.
- In the menus, the sticks or the D-pad move a cursor and **A** taps where it points.
- **Button mapping screen**: see which function each button has and change it, separately for each controller.
- Pressing Android **Back** twice in a row quits the game.

### Extras
- Languages: English, Deutsch, Español, Français, Italiano, plus **Brazilian Portuguese**, **European Portuguese**,
  Polish, Russian, Chinese (Simplified and Traditional) and Arabic (unofficial translations).
- Online features that no longer exist (OpenFeint, "More Games", buying credits in 1.1.6) are turned off.
- Screenshots with a controller shortcut.
- Works on devices that only run 64-bit apps, such as recent Samsung and Pixel phones.

### Android TV
- Shows up on the TV home screen with its own banner and is played with a controller.
- The HUD, the radar frame and the menu buttons are kept away from the screen edges, so TVs that crop the picture
  don't hide them. The background still fills the whole screen. See `margem` under [Settings](#settings).
- Holding **Select** for 2 seconds opens the settings screen.

Requirements
----------------

- Android 8.0 or newer, ARM device (32 or 64 bits), or Android TV 8.0 or newer.
- About 60 MB of free space for the IPA and the extracted game.
- Your own copy of the game: the iPhone/iPod **`.ipa`** of Galaxy on Fire 3D, version **1.1.5** or **1.1.6**, decrypted.

Installation
----------------

1. Download the APK from the [latest release](https://github.com/Alberwood/gof3d-android/releases/latest) and install it.
2. Create the folder `GOFiOS` in your device's internal storage and copy the `.ipa` into it
   (for example `GOFiOS/GalaxyOnFire.ipa`).
3. Open the app and allow access to files.
4. The first start extracts the game, which takes a few seconds. Later starts are fast. If you replace the `.ipa`,
   it is extracted again automatically.

Settings
----------------

**Long-press the app icon → Settings**, or hold **Select** on the controller for 2 seconds.

| Option | What it does |
|---|---|
| Language | Game language (follows the system the first time) |
| Debug | Saves a log of each session to report problems |
| Map buttons | Shows the connected controller; press a button to see or change its function. Hold **Start** for 2 s to leave |

Saving the settings closes the game so they take effect.

**TV margin:** `margem=` in `GOFiOS/config.txt` sets how far (0 to 10, in % of each side) the HUD, the radar frame and
the menu buttons stay from the screen edges. The default is 5 on TVs and 0 on phones. If the radar lines still touch
the edges of your TV, raise it; if there is too much empty space, lower it. On phones keep it at 0: the touch areas of
the on-screen controls don't follow the margin.

Controls
----------------

### On the touchscreen

The game's own controls: stick on the left, fire, turbo and weapon panel on the right, pause at the top. The touchscreen
also works in all menus.

### With a controller

In the menus:

| Button | Action |
|---|---|
| D-pad or either stick | Move the cursor |
| A | Tap where the cursor points |

In flight:

| Button | Action |
|---|---|
| Left stick | Steer |
| A | Fire |
| B | Turbo |
| X | Missile |
| Y | Switch weapon |
| Start | Pause |
| R + Y | Screenshot |

Buttons can be changed in **Settings → Map buttons**.

Folders
----------------

| Folder | Contents |
|---|---|
| `GOFiOS/` | Put the game's `.ipa` here. |
| `GOFiOS/app/` | The extracted game. |
| `GOFiOS/save/` | Your progress. **Back it up** to keep your save. |
| `GOFiOS/config.txt` | Loader settings. |
| `GOFiOS/pads.txt` | Your button mapping for each controller. |
| `GOFiOS/lang/` | Language files. |
| `GOFiOS/screenshots/` | Screenshots. |
| `GOFiOS/logs/` | Logs (only with Debug on). |

To start over, delete `app` (the game is extracted again). Deleting `save` erases your progress.
Uninstalling the app does not remove the `GOFiOS` folder.

Known limitations
----------------

- OpenFeint, online leaderboards and "More Games" do not work (they are hidden).
- In 1.1.6, credits cannot be bought; the game behaves like 1.1.5.
- Mainly tested on a 20:9 phone screen and a 16:9 TV; other screen shapes may show small layout differences.

Reporting bugs
----------------

Open an [issue](https://github.com/Alberwood/gof3d-android/issues) or ask on the Discord server, and include:

- device model and Android version;
- loader version and game version (1.1.5 or 1.1.6);
- what happened and how to repeat it (screenshots help);
- the log: turn on **Settings → Debug**, repeat the problem and send the newest files from `GOFiOS/logs`.

Credits
----------------

- **FISHLABS**, for Galaxy on Fire.
- The **Galaxy on Fire community on Discord** — [The Kaamo Club](https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536).
- The Brazilian Portuguese translation is based on the Zeebo version of the game.
- On 64-bit-only devices the loader uses [Dynarmic](https://github.com/azahar-emu/dynarmic) (0BSD), with
  [oaknut](https://github.com/merryhime/oaknut), [mcl](https://github.com/azahar-emu/mcl), [{fmt}](https://github.com/fmtlib/fmt)
  and [robin-map](https://github.com/Tessil/robin-map) (MIT), and the LLVM libc++ (Apache 2.0 with LLVM exception).
- **Alberwood**, author of the loader.

---

<sub>Galaxy on Fire is a trademark of FISHLABS Entertainment GmbH / Deep Silver FISHLABS. This project is not affiliated
with, endorsed by or sponsored by them, and it does not distribute any game file. The authors do not promote or condone
piracy: use your own, legally obtained copy of the game.</sub>
