# Modern Combat 3 Revived

[![Main menu](screenshots/main-menu.png)](screenshots/main-menu.png)

> Modern Combat 3: Fallen Nation is a game by Gameloft. This is a non-commercial fan project, not affiliated with Gameloft. The game was pulled from the stores years ago. This repo is my private archive, please don't share the release files.

**Download: [Releases](../../releases)**: Android (64-bit) and PC (Windows).

## What I did

I didn't remake the game and I didn't touch the gameplay. The campaign, the weapons, the maps and the enemies are exactly the ones from 2011.

As with Modern Combat 4, I recompiled the whole engine to 64-bit code ahead of time: 28,964 of its 28,968 functions, rebuilt for today's phones. The game now runs as a modern native 64-bit app, at 120 fps on my phone.

Once it was running, I gave it the treatment it deserves on a modern phone:

- **HD textures.** The iOS version had 900+ textures at double resolution: faces, uniforms, weapons and buildings. They're now in the Android game, converted to a format every Android GPU can read.
- **The highest graphics profile on every GPU.** The game only knew the phones of 2011 and gave every newer GPU the low-end profile. Now everyone gets the best one, with 32-bit color, 16x anisotropic filtering and 4x anti-aliasing.
- **Full screen at the screen's native resolution**, edge to edge on today's tall displays.
- **Mission briefings with subtitles in your language.** The original Android version never showed them.
- **Controller support** in the menus and in the game, using the game's own controller mode: the touch controls disappear while you play with the controller. Aiming down sights starts as soon as you press the trigger (or the right mouse button on PC), and a **Hold to aim** option keeps the sights up only while you hold it. Click the right stick to crouch, and push the left stick for the drag quick-time events of the cutscenes (like sliding down the rope); on Android, hold SELECT to pause or resume gyro aiming. Tested with an Xbox layout; PlayStation and Switch controllers use the same button positions.
- **Gyroscope aiming**, with calibration and sensitivity in the game options.
- **Touch controls that work on tall screens**: swiping from the edges to aim no longer triggers Android's back gesture, and the movement stick waits low on the screen and goes back there after you walk (Low by default; Lower or Original in the settings).
- **A crash that closed the game** after going back to the menu from a mission a few times is fixed. It was a bug in the original 2011 engine. So is a crash when starting another mission after quitting one.
- **Slow-motion moments no longer freeze the game.** At today's frame rates the 2011 engine computed zero game time for a frame in slow motion (quick-time events, the bridge in Mission 1), and the aim ended up in an endless loop. Each frame now gets at least one millisecond of game time.
- **Gameplay fixes**: walls no longer turn see-through when you stand right next to them, the rocket launcher in Mission 11 can always be picked up (with touch, keyboard or controller), the briefing narrator always finishes speaking (also on the loading screen: "tap to continue" waits for the end of the narration), the eyelids of the wake-up scenes cover wide screens edge to edge, the on-foot controls no longer show up on the gunship in Mission 2, distant buildings no longer flicker in open areas (the camera only gets its closer clipping distance when something is right in front of it), the out-of-breath sound no longer gets stuck in a loop after sprinting with a keyboard or controller, and the leaves of the big tree in the Mission 1 lobby are no longer drawn in the wrong order (a bug of the original game).
- **New effects drawn by the port** (no Gameloft files), like the ones of the later 1.1.2 version: **dust on the screen** when a grenade explodes near you (a brown veil, dirt on the lens and flying debris, stronger the closer it is). (The headlight glare added in v1.0.15 is off since v1.0.17: on screen it couldn't tell headlights from lit windows and weapons.)
- **The animated Gameloft intro at startup** ("Gameloft Montreal presents"), the one from the other versions of the game: it was in the Android game data, but the Android version never played it. Tap or click to skip it.
- **iOS effects that were hidden in the Android engine**: the lens distortion when you look through a sniper scope, the motion blur when you turn the camera quickly, the glow around bright lights, and the screen effects of the scripted moments (flash, blur, radial blur, freeze-frame). They were all in the Android game, but never turned on.
- **Settings**: long-press the game icon → **Settings**: graphics quality, frame rate limit (max, 90 or 60), an **Anti-aliasing** on/off switch for phones that have trouble with it, **Motion blur**, **Light glow** and **Dust from nearby explosions** on/off, the **Movement stick position**, and **Unlock all missions and the Extreme difficulty** (your save is not changed).

[![HD textures, before and after](screenshots/hd-textures-before-after.png)](screenshots/hd-textures-before-after.png)

*Top: the original Android textures. Bottom: the HD ones.*

## Bring your save (#5)

You can import your own `SaveGame.bin`: tap **REVIVED by RedMemories** in the main menu → **Import**, and pick the file (pick `CheckPoint.bin` too, if you have it, to continue mid-mission; you can also import a `CheckPoint.bin` on its own later). Saves from older versions of the game work too: saves from the 1.1.2 APK are converted automatically, with your name, rank and credits (the original file is kept next to it as `SaveGame.bin.1-1-2`), and player names longer than the game allows are cut to 15 characters. The game checks the file first and makes a backup of your current save in `Download/ModernCombat3Revived/Saves`. **Export** copies your save there, so you can move it to another phone or to the PC.

Your progress stays yours: credits, rank and unlocks are the ones in your save, nothing is unlocked for you.

Saves from the old Gameloft APKs should work too, since the file format is the same, but I didn't have one to test. If yours is rejected, please attach it to issue #5.

## Offline, no ads

The game is fully offline, with no ads and no tracking. Gameloft's online services don't exist anymore: the game never reaches them, and the buttons that sent you there (LIVE!, Twitter, Customer care, the "+" that opened the paid shop) are gone. The in-game shop that uses the credits you earn by playing still works. The game data is packed inside the APK, so there's nothing to download separately.

Multiplayer is hidden in this version: it comes in a later update.

[![Briefing](screenshots/briefing.png)](screenshots/briefing.png)

## Install

### Android

1. Download `ModernCombat3Revived.apk` from **Releases**
2. Install it
3. Open it. The first launch takes a few seconds to unpack the game, after that it starts right away

If Android says **"App not installed"** or **"package appears to be invalid"**, the download was cut short: the full APK is about **1.31 GB** (the update one about 29 MB). Delete it and download it again, ideally with another browser.

Requirements: 64-bit Android phone with **Android 10 or newer**, about **4 GB** of free space. I play it on a Galaxy S26 Ultra. I haven't tried it on phones without a Snapdragon chip yet (MediaTek Dimensity, Exynos, Google Tensor), but I checked all the game's shaders against a strict graphics driver, the kind those phones use, and fixed the one that would have broken there. If you play on one of them, let me know how it runs.

### PC (Windows 10/11, 64-bit)

1. Download `ModernCombat3Revived-PC.zip` from **Releases** and extract it
2. Double-click `ModernCombat3Revived.exe`

Nothing else to install. It needs a graphics card with Direct3D 11. Keyboard and mouse (WASD, mouse to aim, left click fire, right click aim, R reload, G grenade, Shift sprint, Esc pause) or a controller. During cutscenes the mouse works as a finger: click and drag for the on-screen actions, like sliding down the rope in the first mission (W A S D or the left stick work too). All the controls and options are in `README.txt` inside the zip.

**Settings on PC**: hold **Shift** while starting the game, or double-click `Settings.bat`, to open the settings window: full screen or window size, frame rate limit, anti-aliasing, graphics quality, light glow, motion blur, dust from nearby explosions, language, mouse sensitivity and unlock all missions. They're saved in `settings.ini` next to the game, and updates don't overwrite it.

Your PC save is in the `save\app` folder: click **REVIVED by RedMemories** in the main menu to open it. Phone and PC saves are the same file, so you can move your progress between them.

[![PC](screenshots/pc-main-menu.png)](screenshots/pc-main-menu.png)

### Updates

When a new version comes out you don't need the big download again: install `ModernCombat3Revived-update.apk` over the game, or extract `ModernCombat3Revived-PC-update.zip` over your PC folder. Your saves are kept.

## Reporting problems

- **Android:** go to the home screen, **long-press the game icon → Save report**. The file is saved in `Download/ModernCombat3Revived`. If the game crashes, a report is saved there automatically.
- **PC:** `save\log.txt` in the game folder.

Please open an issue with the file and say which version you have: it's on the main menu, next to **REVIVED**.

## Screenshots

[![Helicopter](screenshots/helicopter.png)](screenshots/helicopter.png)

[![Rooftop](screenshots/rooftop.png)](screenshots/rooftop.png)

[![Mission 1](screenshots/mission-1.png)](screenshots/mission-1.png)

## What's next

- multiplayer, in a separate update
- ragdoll physics: people asked for them. MC3's engine has no physics engine at all (its deaths are animations), so it would mean adding one from scratch. I want to look into it, but no promises

## Credits

Revived by **RedMemories**

Thanks to the [dynarmic](https://github.com/azahar-emu/dynarmic) project: its ARM decoder is the base of the recompiler, and it runs the game engine in the PC version.

Original game by Gameloft.

## 🎮 What should I revive next?

Request a game or vote for the next one on **[redmemories.it](https://www.redmemories.it)**: the most voted games are the first ones I look at.

## ☕ Support my work

If you enjoy my projects and would like to support my work, you can send a tip in **USDC on the Polygon network**. Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

```
0x0e1C11ccA29E9D2AAa9384eE0d5464f4d079E61D
```

⚠️ Send only **USDC on Polygon** to this address: other tokens or networks could be lost.

Thank you for your support! ❤️
