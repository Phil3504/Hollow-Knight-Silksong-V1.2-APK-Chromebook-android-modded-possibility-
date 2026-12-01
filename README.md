# 🪡 Hollow Knight: Silksong — Android / Chromebook port (v1.2.0 APK) + mods

![Game](https://img.shields.io/badge/Game-Silksong%20v1.2.0-2ea44f)
![Loader](https://img.shields.io/badge/Mod%20loader-BepInEx-blue)
![Platform](https://img.shields.io/badge/Platform-Android%20%C2%B7%20ChromeOS-orange)
![Input](https://img.shields.io/badge/Input-Touch%20%C2%B7%20Keyboard%20%C2%B7%20Gamepad-blue)
![Content](https://img.shields.io/badge/Content-APK%20%2B%2020%20mods%20%2B%208%20saves-purple)
![Status](https://img.shields.io/badge/Status-Unofficial%20repost-lightgrey)

The **unofficial Android port** of *Hollow Knight: Silksong* **v1.2.0**, together with a curated set of **mods**
and **save files** for it. Runs on Android phones/tablets and on Chromebooks that run Android apps.
The port embeds **BepInEx** as its mod loader: a mod is simply a folder dropped into `BepInEx/plugins/`.

> ### ⚠️ This is a REPOST — read before downloading
> * **Apart from the Android build of the Sherma Performance Pack (vibe-coded by the maintainer from the original
>   PC mod, see credits) and this README, nothing here was created by the maintainer of this repository.** The APK in the
>   [Releases](https://github.com/Phil3504/Hollow-Knight-Silksong-V1.2-APK-Chromebook-android-modded-possibility-/releases)
>   and the mod pack are **reposted** from their original sources (ApkVision.org, Nexus Mods, the mods' authors).
>   The mods were not audited, the APK was not audited: they are provided **as-is**.
> * **No responsibility.** The maintainer of this repository takes **NO responsibility whatsoever** for
>   anything that happens through the use of these files — damage to your device, data loss, corrupted or
>   deleted saves, crashes, security issues, network activity, legal consequences, or anything else.
>   **Everything you do with these files is at your own risk.**
> * This is an **unofficial, fan-made port**, in no way affiliated with or endorsed by **Team Cherry**.
>   *Silksong* is a commercial game: **buy it** on PC/Switch/PlayStation/Xbox if you enjoy it.

---

## 📦 What you get

| Where | File | What it is |
|-------|------|------------|
| **Releases** | `Silksong-v1.2.0-full-apkvision.apk` (≈ 1.85 GB) | The Android port, game **v1.2.0** — ApkVision **“Full”** build |
| Repo | `Silksong-Mods-v1.2.0-apkvision.zip` (12.6 MB) | ApkVision **Mod Pack v1.2.0** — 19 mods + 8 save files |
| Repo | `ShermaPerformancePack 313 2.6.0 2026-09-01T19-14Z CcDEpT2I1.zip` | **Sherma Performance Pack v2.6.0** — Android build vibe-coded by the maintainer from the original PC mod (see credits) |
| Repo | `README.md` | This guide |

```
Silksong-Mods-v1.2.0-apkvision.zip
└── Silksong Mods - ApkVision.org (1.2.0)/
    ├── <Mod Name>/<Mod>.zip                        # 19 mods, one folder each
    └── Silksong Saves/
        ├── Classic Mode/  (4 × user4.dat)
        └── Steel Soul/    (4 × user4.dat)
```

## 🎮 The Android port in short

* **Unofficial port** of *Silksong* **1.2.0** with on-screen **touch controls** — package name `com.game.silksong`.
* **Input:** touch; **USB/Bluetooth keyboards and gamepads are supported** (the mods' F-key hotkeys work with a physical keyboard).
* **Mod loader:** BepInEx → `Android/data/com.game.silksong/files/BepInEx/plugins/`. A **floating window**
  inside the game lets you install/remove mods (needs *Mod Deleter* installed manually first — see below).
* **Offline game:** no account, no login. ≈ 1.85 GB, ABIs `arm64-v8a` + `armeabi-v7a`, Android 6.0+, English UI.
* ApkVision also publishes a separate **“MOD Menu”** build (God Mode, One-Hit Kill, unlimited silk,
  +999 999 beads, infinite jumps — documented as arm64-v8a only). The APK hosted here is the **“Full”** build.

## 🌐 Network activity observed during testing

While testing, the APK was seen sending **outbound internet requests** to **Tencent** and a few other hosts.
The traffic looked like ordinary SDK/telemetry calls — **nothing visibly malicious** — but it was **not audited**.
The game does not need internet to run: if you prefer, **deny network access** to the app
(*Settings → Apps → Silksong → Mobile data & Wi-Fi → off*) — single-player is unaffected.

---

## 📥 Installation

### 1. Base game

1. Download `Silksong-v1.2.0-full-apkvision.apk` from the **[Releases](https://github.com/Phil3504/Hollow-Knight-Silksong-V1.2-APK-Chromebook-android-modded-possibility-/releases)** page.
2. Allow **Install unknown apps** for your browser/file manager
   (Android: *Settings → Apps → Special access → Install unknown apps*;
   ChromeOS: *Settings → Apps → Google Play Store → Manage Android preferences* → same menu).
3. Install the APK (≈ 2 GB free space needed, more for the game data) and **launch the game once** so it creates
   its folders — `Android/data/com.game.silksong/files/BepInEx/plugins/` should now exist
   (on some builds the `files/` level is absent; what matters is finding `BepInEx/plugins`).

### 2. Mods — Method A: in-game floating window

1. Copy **Mod Deleter** in manually first (Method B below) and restart the game.
2. Tap the **floating button** → choose *mod* → pick the mod's `.zip`.
3. **Restart the game** after each installation.

### 3. Mods — Method B: manual copy (always works)

1. Unzip `Silksong-Mods-v1.2.0-apkvision.zip` (and the Sherma archive) somewhere.
2. Unzip the chosen mod archive. Keep the structure the mod ships with:
   `BonfireTeleport/BonfireTeleport.dll`, `ChristmasTreeMod/ChristmasTreeMod.dll + ChristmasTree.png`,
   `SSMP/SSMP.dll + BouncyCastle.Cryptography.dll + plugin.json + Resource/ + Ui/`…
   If a mod zip holds a **bare `.dll` at its root, create a folder named after the mod** and put the DLL inside.
3. Copy that folder into:

   ```
   Android/data/com.game.silksong/files/BepInEx/plugins/<ModName>/
   ```

   * **Phone:** [ZArchiver](https://play.google.com/store/apps/details?id=ru.zdevs.zarchiver) (or any file manager with `Android/data` access — Android 11+ hides that folder).
   * **Chromebook:** the Files app may not show `Android/data` — install ZArchiver from the Play Store, or use ADB.
   * **ADB** (from a PC): `adb push <ModName> /sdcard/Android/data/com.game.silksong/files/BepInEx/plugins/`
4. Restart the game. Mods with a settings panel (Relaxed Mode, Untouchable, Guts, Silksong Zoom, Needolin Silk Regen)
   register themselves with the port's in-game mod menu.

```
BepInEx/
└── plugins/
    ├── ModDeleter/ModDeleter.dll
    ├── RelaxedMode/RelaxedMode.dll
    ├── ChristmasTreeMod/
    │   ├── ChristmasTreeMod.dll
    │   └── ChristmasTree.png
    └── ShermaPerformancePack/ShermaPerformancePack.dll
```

### 4. Saves

Each save archive contains a single `user4.dat` (the Silksong save file).

1. **Back up** the game's current `user4.dat` (it lives in the game's data folder under `Android/data/com.game.silksong/`).
2. Extract the chosen save archive — ⚠️ `100_classic_progress.zip` is a **7-Zip** archive despite its extension (ZArchiver / 7-Zip open it).
3. Replace the game's `user4.dat` with the extracted one and start the game. To undo: restore your backup.

| Mode | Save | `user4.dat` |
|------|------|-------------|
| Classic | `100_classic_progress.zip` — 100 % completion | 410 KB |
| Classic | `Cursed_save.zip` — cursed save | 341 KB |
| Classic | `Quick+start.zip` — quick start | 71 KB |
| Classic | `wanderer_starter.zip` — Wanderer starter save | 66 KB |
| Steel Soul | `100_steel_progress.zip` — 100 % completion | 427 KB |
| Steel Soul | `High-speed_completion_save.zip` — speed-run completion | 428 KB |
| Steel Soul | `High-speed_passage_save.zip` — speed-run passage | 172 KB |
| Steel Soul | `void_soul.zip` | 66 KB |

### 5. Removing a mod

* **In game:** Mod Deleter → floating button → **Delete** → pick the folder → confirm → restart
  (the `Customizer` folder is protected and never deleted).
* **Manually:** delete the mod's folder from `BepInEx/plugins/` while the game is closed.

---

## 🧩 Mods explained

All mods target game version **1.2.0** and are loaded by BepInEx. Settings marked *panel* are editable from an
in-game GUI (touch-friendly); *hotkeys* need a physical keyboard (supported by the port).

### 🛠️ Utility & performance

* **Mod Deleter** — `ModDeleter.dll`
  Adds a **Delete** button to the port's floating window. It lists the mod folders found in `BepInEx/plugins`,
  asks for confirmation, deletes the folder and asks for a game restart. Protects the `Customizer` skin folder.
  **Install it manually first**: it is what makes the floating window's mod installer usable.
* **Sherma Performance Pack v2.6.0 — Android build** — `ShermaPerformancePack/ShermaPerformancePack.dll`
  Big optimisation pack for weak hardware (details in the [Performance](#-performance-chromebooks--low-end-phones) section).
  The **original** is the PC mod by **17SunAndMoon17** ([Nexus Mods #313](https://www.nexusmods.com/hollowknightsilksong/mods/313)).
  The DLL shipped here is an **Android version, vibe-coded (AI-assisted) by the maintainer of this repository from that original**
  — all credit for the original work goes to its author.

### 🟢 Easy mode & cheats

* **Relaxed Mode** — `RelaxedMode.dll` — *panel*
  *Gameplay:* all damage reduced to **1 mask**, longer invincibility frames (duration in ms), Rosary-bead and
  shard multipliers, **free 1-silk abilities** (Swift Step, Clawline…), custom Maggot mechanic, variable healing cost.
  *Quality of life:* Compass / Magnet / Wall Cling work **without being equipped**, map updates instantly
  (no bench needed), delivery-quest timers removed, intro screens skipped, skills/tools **equippable anywhere**.
* **Untouchable** — `Untouchable.dll` — *panel*
  Three modes: **Ethereal** (attacks pass through you — no hit), **God Mode** (invincible),
  **Endure** (you can never drop below 1 HP).
* **Infinite Cogflies** — `Infinite Cogflies/InfiniteCogflies.dll`
  Infinite Cogwork Flier charges; option `instantAttack` for immediate attacks.
* **Needolin Silk Regen** — `NeedolinSilkRegen.dll` — *panel*
  Regenerates silk while you play the Needolin: base amount, extra against enemies, regen cap, “ignore max silk”,
  regen sound, optional “requires Spider Strings tool”.
* **Guts** — `Guts.dll` — *panel*
  Needle size multiplier, 0 – 20×.
* **Silksong Zoom** — `SilksongZoom.dll` — *panel*
  Camera zoom from 0.2 to 3 (lower = you see more of the room). Reset button back to 1.00.
* **Health Bar** — `HealthBar.dll`
  On-screen **boss health bar** with the boss's name and current/max HP numbers.

### 🎯 Gameplay

* **Bonfire Teleport** — `BonfireTeleport.dll`
  Teleport to the **benches / respawn points you have already visited** (works from the map pins).
  Options: only allow teleporting while sitting on a bench, only in safe areas, reset scene music on arrival.
* **Rebirth Anywhere** — `RebirthAnywhere.dll` — *hotkeys* (F9 toggle, F10 debug)
  Records your current scene/entry gate as a **custom respawn point**, so dying sends you back **where you were**
  instead of the last bench. Tools are replenished on respawn.
* **Pantheon of Pharloom** — `PantheonOfPharloom.dll` + `icon.png`, `elev_chain.png`
  *Godhome* for Silksong: **4 pantheons** (more bosses in each), **every boss** of the game on three difficulties
  (Attuned / Ascended / Radiant), per-fight **bindings** (self-nerfs) you can toggle. Fine-tuning options unlock
  with your overall save progress.
  ⚠️ **On game version 1.2.0 this mod disables save progress and may break your save** (its own `readme.txt`).
  Use a **dedicated save slot** and keep a backup.
* **Double Enemies** — `DoubleEnemiesMod.dll`
  Doubles the enemies in the game. Ships with stability fixes for a few scripted fights/gates
  (Last Judge, Great Gate, Mossberry, Coral Tower…).

### 🎨 Cosmetic & companions

* **Afterimage** — `AfterimageMod.dll`
  Coloured **afterimage trail** behind Hornet. Configurable spawn interval, lifetime, start/end colours (hex),
  and the time windows for spawning afterimages while walking or turning.
* **Customizer** — `Customizer.dll`
  **Custom Hornet skins**: put your textures in a `Customizer` folder, an `active.txt` file selects the active skin.
* **CustomizerT2DOnly** — `CustomizerT2DOnly.dll`
  Lighter **tk2d-only variant** of Customizer (swaps tk2d sprite textures only).
* **Flea Companion** — `FleaCompanion.dll` + `Awoo/` sprite sheets
  A **pet flea** that follows Hornet everywhere: follow offset/lag, idle radius, spin, “Awoo” animation,
  falls asleep after N idle seconds, custom sprite sheets (`Awoo/Awoo1`, `Awoo/Awoo2`), volume/shake options,
  toggle and respawn keys.
* **Christmas Tree Mod** — `ChristmasTreeMod/ChristmasTreeMod.dll` + `ChristmasTree.png`
  Spawns a decorated **Christmas tree** in **Bellhart** (`Belltown` scene). Purely cosmetic.
* **Needolin Custom Song** — `NeedolinCustomSong.dll` + `Naming Structure.txt`
  Replace the Needolin's music with **your own tracks**: `needolin_main.mp3`, `needolin_main2.mp3`…
  (as many main loops as you want, they rotate), `needolin_background.mp3`, `needolin_up.mp3`, `needolin_down.mp3`.
  Formats: **mp3 / ogg / wav**. Full naming rules in `Naming Structure.txt` (English + 中文).

### 🌐 Multiplayer

* **Silksong Multiplayer (SSMP)** — `SSMP.dll`, `BouncyCastle.Cryptography.dll`, `plugin.json`, `Resource/`, `Ui/`
  **Online co-op** mod (client + server, with its own UI, entity registry and save handling).
  ⚠️ Needs a game server and the port's networking — **not expected to work** on the Android port. Included for completeness.

---

## ⚡ Performance (Chromebooks & low-end phones)

* Install the **Sherma Performance Pack**: RAM/VRAM cleanup on every scene change, **transition-stutter fix**,
  **FPS counter** (F8 toggle / F9 menu), target FPS & VSync settings, **“Fake FSR”** resolution presets
  (450p / 640p / 720p / 800p / 960p, hotkeys), GC smoothing, and optional **visual killers**
  (ambient particles, torch fire, fog, 2D shadows, vignette, flashes, blur, bloom/tonemap), distance throttles and
  a long list of allocation fixes. Presets: **Quality / Balanced / Potato / Custom**.
  Install path: `BepInEx/plugins/ShermaPerformancePack/ShermaPerformancePack.dll` (keep the folder name).
* Avoid stacking heavy mods (**SSMP**, **Double Enemies**, **Flea Companion**) on weak hardware.
* Prefer the **arm64-v8a** build on 64-bit ARM phones and ARM Chromebooks.
* **Intel/AMD Chromebooks** run this ARM APK through ChromeOS's ARM translation layer: it works, but expect a
  noticeably lower framerate than on native ARM hardware. Keep enough free space for the Android container
  (APK ≈ 1.85 GB + game data + mods).

## 🐛 Known issues

* **Pantheon of Pharloom** disables save progress on 1.2.0 and may corrupt saves — dedicated save slot + backup.
* The floating window's mod installer only works once **Mod Deleter** has been copied in manually.
* `Silksong Saves/Classic Mode/100_classic_progress.zip` is a **7-Zip** archive with a `.zip` extension.
* `Android/data` is hidden/blocked on Android 11+ unless you use ZArchiver (or ADB).
* **SSMP** needs a server and the port's networking — not expected to work.
* Too many mods at once (or several GUI mods) can lower the framerate or cause stutter on scene changes.
* See [Network activity](#-network-activity-observed-during-testing): the APK talks to Tencent & others.

---

## 📜 Credits & disclaimer

* **Team Cherry** — *Hollow Knight* and *Hollow Knight: Silksong*, all assets, music and characters belong to them.
  This is an **unofficial fan repost**, not affiliated with or endorsed by Team Cherry. **Please buy the official game.**
* **ApkVision.org** — the Android port (v1.2.0 “Full” APK) and the v1.2.0 mod pack, reposted here.
* **17SunAndMoon17** — author of the original **[Sherma Performance Pack](https://www.nexusmods.com/hollowknightsilksong/mods/313)** (Nexus Mods #313), the PC mod this Android build derives from.
* **Android build of Sherma Performance Pack** — vibe-coded (AI-assisted) **from that original by the maintainer of this
  repository (@Phil3504)**. It is not an official release of the original mod; credit for the original work goes to 17SunAndMoon17.
* Every other mod belongs to **its respective author**; this repository only re-packages them for convenience.
* **THE MAINTAINER ASSUMES NO RESPONSIBILITY OR LIABILITY OF ANY KIND.** The APK, the mods, the saves and this
  guide are provided **as-is**, without any warranty, for testing purposes. You are solely responsible for how you
  use them and for anything that may happen to your device, your data or your saves. **Always keep a backup.**
