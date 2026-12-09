<div align="center">

<img src="assets/banner.png" alt="Five More Minutes: defend your sleep against the whole family" width="100%" />

<br>

![Platform](https://img.shields.io/badge/Web-React%20%2B%20Vite-61DAFB?style=flat-square&logo=react&logoColor=white)
![Android](https://img.shields.io/badge/Android-Kotlin%20%2B%20Compose-3DDC84?style=flat-square&logo=android&logoColor=white)
![Levels](https://img.shields.io/badge/levels-50-FFB300?style=flat-square)
![Version](https://img.shields.io/badge/version-1.0.0-E8643C?style=flat-square)

> *"Just five more minutes!"* Defend your sleep against your whole family in a 2D top-down cartoon shooter.

</div>

**Five More Minutes** is a fast 2D top-down arcade gun-fighting game with **50 levels**, boss fights, upgradeable weapons and six home locations. It runs in the **browser** (phone, tablet and desktop) and as a native **Android app**.

## Screenshots

<div align="center">

| Home | Levels | Gameplay | Paused |
|:---:|:---:|:---:|:---:|
| <img src="assets/1.jpeg" width="210" alt="Home screen" /> | <img src="assets/2.jpeg" width="210" alt="Level map" /> | <img src="assets/4.jpeg" width="210" alt="Gameplay" /> | <img src="assets/5.jpeg" width="210" alt="Pause menu" /> |

| Blasters shop | Safety upgrades | Get coins | Settings |
|:---:|:---:|:---:|:---:|
| <img src="assets/6.jpeg" width="210" alt="Blasters shop" /> | <img src="assets/7.jpeg" width="210" alt="Safety upgrades" /> | <img src="assets/8.jpeg" width="210" alt="Get coins tab" /> | <img src="assets/3.jpeg" width="210" alt="Settings" /> |

</div>

---

## Table of contents

- [Screenshots](#screenshots)
- [Features](#features)
- [Gameplay](#gameplay)
- [Controls](#controls)
- [Weapons](#weapons)
- [Enemies](#enemies)
- [Power-ups and pickups](#power-ups-and-pickups)
- [Coins and rewarded ads](#coins-and-rewarded-ads)
- [Locations](#locations)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Run the web version](#run-the-web-version)
- [Build the Android app](#build-the-android-app)
- [Save data](#save-data)
- [Credits](#credits)

---

## Features

- **50 levels** with wave-based enemy spawns, increasing difficulty and boss levels
- **5 weapons** with different fire rates, ranges and special effects, each upgradeable
- **8 enemy types**, including mini-bosses and a final boss
- **Power-ups**: shield, rapid fire, multi-shot, slow motion, pillow blast, health and armor
- **Dash**, reload, health kit and shield abilities
- **Auto-aim** that turns toward the nearest enemy, with optional **auto-shoot**
- **Weapon shop and upgrades**: spend the coins you earn in levels, with separate **Blasters**, **Safety** and **Get Coins** tabs
- **Rewarded ad for coins** in the Android app (watch a video, get +100 coins)
- **6 themed locations** with solid furniture obstacles
- **Responsive**: touch twin-stick controls on phones and tablets, keyboard and mouse on desktop
- **Installable web app** (PWA manifest and icons included)
- **Native Android app** written in Kotlin and Jetpack Compose
- Progress, coins, upgrades and settings are saved automatically

## Gameplay

Each level sends waves of enemies into your room. Survive the waves, defeat every enemy, collect coins and power-ups, and clear the level to unlock the next one. Every few levels a **boss** appears. Coins earned in levels are spent in the **Weapon Shop** on new weapons and upgrades for damage, fire rate, magazine size and reload speed.

Other systems in the game:

- **Combo and fever**: chaining kills builds a combo and can trigger a fever state
- **Endless mode** support in the engine
- **Camera shake, hit-stop, particles and floating damage text** for game feel
- **Safety upgrades** to improve your survivability between levels

## Controls

### Desktop (web)

| Action | Key / input |
| --- | --- |
| Move | `W` `A` `S` `D` or arrow keys |
| Aim | Mouse |
| Shoot | Left mouse button or `Space` |
| Dash | `Shift` |
| Reload | `R` |
| Use health kit | `Q` |
| Use shield | `E` |
| Switch weapon | `1` to `5` |

### Mobile and tablet (web and Android)

| Action | Control |
| --- | --- |
| Move | Left virtual joystick |
| Aim and shoot | Right virtual joystick |
| Dash | **DASH** button |
| Reload | Reload button |
| Health kit / shield | Quick-use buttons next to the weapon bar |
| Auto-aim | Turn on in **Settings** |

The Android app runs in **landscape** mode.

## Weapons

| # | Weapon | Description |
| --- | --- | --- |
| 1 | Basic Foam Blaster | Starter weapon, reliable and balanced |
| 2 | Rapid Dart Blaster | High fire rate |
| 3 | Laser Tag Blaster | Precise ranged weapon |
| 4 | Fluffy Pillow Cannon | Heavy, area-damage shots |
| 5 | Hyper Snooze Blaster | Top-tier weapon |

Each weapon can be upgraded in four areas, up to level 5: **damage**, **fire rate**, **magazine size** and **reload speed**.

## Enemies

| Enemy | Role |
| --- | --- |
| Nosy Sibling | Basic enemy |
| Slipper Mom | Ranged attacker (throws slippers) |
| Grumpy Dad | Heavier enemy |
| Strict Teacher | Tough enemy |
| Zoomie Dog | Fast runner |
| Angry Mom (Mini-Boss) | Mini-boss |
| Mega Alarm Clock | Boss |
| Supreme Wake-Up Titan | Boss |

Level names include *Just Woke Up*, *Slipper Warning*, *Barking Madness*, *The Final Five Minutes*, *Pop Quiz Ambush* and the last boss *Ultimate Snooze Victory*.

## Power-ups and pickups

- **Coin**: currency for the shop
- **Armor vest**: extra protection
- **Health kit**: restores health
- **Shield**: absorbs damage
- **Pillow blast**: area attack
- **Rapid fire**: faster shooting for a short time
- **Multi-shot**: fires extra projectiles
- **Slow motion**: slows the world for a short time

## Coins and rewarded ads

Coins come from playing levels. In the **Android app** the shop also has a **Get Coins** tab:

| Option | Reward | Status |
| --- | --- | --- |
| Watch an Ad | +100 coins | Working, uses Google AdMob rewarded video |
| Small Pack | +250 coins | Placeholder, shows "Play Billing Required" |
| Medium Pack | +750 coins | Placeholder, shows "Play Billing Required" |
| Large Pack | +2000 coins | Placeholder, shows "Play Billing Required" |

The rewarded ad currently uses Google's **test ad unit ID**, so only test ads are shown. Replace `TEST_REWARDED_AD_UNIT_ID` in `RewardedAdManager.kt` and the AdMob app ID in `AndroidManifest.xml` with your own before publishing. The coin packs are not connected to Google Play Billing yet. The web version has no Get Coins tab.

## Locations

1. Cozy Wood Bedroom
2. Midnight Gamer Den
3. Sunday Morning Suite
4. Living Room Lounge
5. Midnight Kitchen
6. Backyard Patio

## Tech stack

### Web

- [React](https://react.dev/) 19 and TypeScript
- [Vite](https://vite.dev/) for dev server and build
- [Tailwind CSS](https://tailwindcss.com/) 4
- HTML5 **Canvas 2D** for rendering, with a custom game engine
- Web Audio for sound
- `motion` and `lucide-react` for UI animation and icons
- `localStorage` for save data

### Android

- Kotlin and **Jetpack Compose** (Material 3)
- Custom Canvas renderer and game engine in Kotlin
- `ViewModel` and Kotlin coroutines
- Google AdMob (`play-services-ads`) for the rewarded video
- Min SDK 24, target SDK 35, JVM 17, version 1.0.0
- Application ID: `com.fivemoreminutes.game`

> The web and Android versions are **separate codebases** with the same game design. A gameplay change needs to be made in both.

## Project structure

```
Five-More-Minutes/
├── assets/                   # README banner and screenshots
├── index.html                # Web entry, meta tags, PWA links
├── vite.config.ts
├── package.json
├── public/
│   ├── icons/                # App icons
│   ├── assets/               # Game images
│   └── manifest.webmanifest  # PWA manifest
├── src/                      # Web version
│   ├── App.tsx               # Screens and game flow
│   ├── components/           # Menu, HUD, shop, level select, joysticks, modals
│   └── game/
│       ├── engine.ts         # Game loop, enemies, bullets, collisions, waves
│       ├── renderer.ts       # Canvas drawing
│       ├── audio.ts          # Sound effects and music
│       ├── data.ts           # Weapons, enemies, maps, 50 levels
│       ├── save.ts           # Save and load
│       └── types.ts          # Shared types
└── android/                  # Native Android version
    └── app/src/main/java/com/fivemoreminutes/game/
        ├── MainActivity.kt
        ├── engine/GameEngine.kt
        ├── data/GameCatalog.kt
        ├── model/GameModels.kt
        ├── repository/SaveRepository.kt
        ├── audio/SoundEngine.kt
        ├── ads/RewardedAdManager.kt
        └── ui/
            ├── canvas/       # Canvas renderer
            ├── components/   # Joystick and visual components
            ├── screens/      # Menu, gameplay, shop, level select, settings
            ├── theme/
            └── viewmodel/GameViewModel.kt
```

## Run the web version

**Requirements:** Node.js 18 or newer.

```bash
npm install
npm run dev        # http://localhost:3000
```

If `npm install` stops with a peer dependency (`ERESOLVE`) error, run `npm install --legacy-peer-deps`.

Other commands:

```bash
npm run build      # production build in dist/
npm run preview    # preview the production build
npm run lint       # TypeScript type check
```

The game needs no API key to play.

### Deploy the web version

The `dist/` folder after `npm run build` is a static site. Upload it to any static host, for example GitHub Pages, Netlify, Vercel, Cloudflare Pages or itch.io (zip the contents of `dist/`).

## Build the Android app

**Requirements:** Android Studio (latest stable), Android SDK 35, and **JDK 17 or 21**.

1. Open the **`android/`** folder in Android Studio (not the repository root).
2. Go to **Settings, Build, Execution, Deployment, Build Tools, Gradle** and set **Gradle JDK** to `jbr-17` or `jbr-21`. Gradle 8.9 does not work with JDK 25.
3. Click **Sync Project with Gradle Files**.
4. Select a device or emulator and press **Run**.

Before a Play Store release, replace the AdMob **test** IDs with your own (see [Coins and rewarded ads](#coins-and-rewarded-ads)).

To make a release build for the Play Store, create a signing keystore, add a `signingConfig` to `android/app/build.gradle.kts`, then use **Build, Generate Signed App Bundle / APK**. Never commit your keystore or passwords.

## Save data

- **Web:** saved in the browser's `localStorage`. Clearing site data or switching browsers resets progress.
- **Android:** saved on the device by the app's save repository.

Saved data includes unlocked levels, best scores, coins, owned weapons and upgrades, and settings (sound, auto-aim, auto-shoot).

## Credits

- Created by **Kashif Mashi**
- GitHub: [Kashif-Mashi](https://github.com/Kashif-Mashi)