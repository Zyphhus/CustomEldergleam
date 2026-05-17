# CustomEldergleam
### Vanilla Gameplay mods but with the visuals of ElderGleam

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Game](https://img.shields.io/badge/Skyrim-1.5.97-orange)
![Status](https://img.shields.io/badge/Status-Active-green)
![Author](https://img.shields.io/badge/Author-Zyphhus-purple)

> **This is an add-on guide, not a standalone Wabbajack list.** There is no
> `.wabbajack` file to install here. You install **ElderGleam Next-Gen Visuals**
> first via Wabbajack, then add the mods in this guide manually through Mod
> Organizer 2.

---

## Contents

- [What is CustomEldergleam?](#what-is-customeldergleam)
- [Requirements](#requirements)
- [Installation](#installation)
  - [Step 1 — Install ElderGleam First](#step-1--install-eldergleam-first)
  - [Step 2 — Replace HDT-SMP](#step-2--replace-hdt-smp)
  - [Step 3 — Install UI Mods](#step-3--install-ui-mods)
  - [Step 4 — Install Gameplay Mods](#step-4--install-gameplay-mods)
  - [Step 5 — Install Animation Mods](#step-5--install-animation-mods)
  - [Step 6 — Install Camera](#step-6--install-camera)
- [Verifying Your Install](#verifying-your-install)
- [Launching the Game](#launching-the-game)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

For a condensed technical reference (load order, manual fixes, and conflict
rules in one place), see **[docs/ADDON_GUIDE.md](docs/ADDON_GUIDE.md)**.

---

## What is CustomEldergleam?

CustomEldergleam is a curated add-on built on top of **[ElderGleam Next-Gen Visuals](https://github.com/CaptPandaYT/Eldergleam-NG)** by CaptPandaYT. It keeps everything ElderGleam does for visuals while adding a focused set of vanilla-friendly gameplay, UI, and combat mods.

**All visual credit goes to CaptPandaYT and the ElderGleam team.** This list simply adds gameplay and UI enhancements on top of their incredible work.

### What's Added
- **Nordic UI** — complete HUD and interface overhaul
- **TrueHUD** — modern health/stamina/magicka bars with Nordic styling
- **QuickLoot IE** — loot without opening containers, styled to match Nordic UI
- **Ordinator** — massive perk tree overhaul, vanilla friendly
- **True Directional Movement** — modern third-person movement
- **Precision** — accurate melee hit detection
- **SmoothCam** — smooth third-person camera
- **Experience** — exploration and quest-based leveling
- Combat improvements, animation overhauls, and more

---

## Requirements

| Requirement | Notes |
|------------|-------|
| **Own** the Anniversary Edition upgrade | Required for the Creation Club content the list expects. You buy/own AE — you do **not** run the AE executable. |
| Skyrim **runtime 1.5.97** | The game must be **downgraded to 1.5.97**. ElderGleam runs on the 1.5.97 runtime, not the 1.6.x AE executable. |
| All DLC | Dawnguard, Hearthfire, Dragonborn |
| Nexus Mods Account | Free account sufficient, Premium recommended |
| Mod Organizer 2 | Latest version |
| ElderGleam v4.0 | **Must be installed first** |

> **Own AE, run 1.5.97.** This is the standard setup for stable lists: you must
> *own* the Anniversary Edition upgrade so you have all the Creation Club
> content, but the game itself runs on the **downgraded 1.5.97 runtime** — not
> the 1.6.x Anniversary Edition executable. ElderGleam's Wabbajack installer
> handles the downgrade; just make sure you own AE and have launched the game
> once on a clean install first.

### System Requirements
Inherits ElderGleam's requirements. Refer to the [ElderGleam ReadMe](https://github.com/CaptPandaYT/Eldergleam-NG) for specs.

---

## Installation

### Step 1 — Install ElderGleam First
Follow the full installation instructions at:
**https://github.com/CaptPandaYT/Eldergleam-NG**

Before you start, confirm you **own the Anniversary Edition upgrade** and have
all Creation Club content downloaded, and that you've launched Skyrim once on a
clean install. ElderGleam's installer runs on the **1.5.97 runtime** and will
downgrade the executable for you — do not manually update to 1.6.x afterward.

Do not proceed until ElderGleam is installed and launching correctly.

### Step 2 — Replace HDT-SMP
The version of HDT-SMP bundled with ElderGleam can cause crashes when loading saves after combat. Replace it with the newer Faster HDT-SMP:

1. In MO2's left panel, find the **HDT-SMP** mod that ships with ElderGleam and **disable** it
2. Download **Faster HDT-SMP v3.0.4** from [Nexus](https://www.nexusmods.com/skyrimspecialedition/mods/57339)
3. Install it through MO2 and place it in the same load-order position the old HDT-SMP occupied

### Step 3 — Install UI Mods
Install each mod through MO2 in this exact order. Place each one **below** the previous in MO2's left panel.

| # | Mod | Link | FOMOD Notes |
|---|-----|------|-------------|
| 1 | TrueHUD - HUD Additions | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/62775) | Default |
| 2 | NORDIC UI - Interface Overhaul | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/49881) | ✅ Check **HUD (SkyHUD)** and **Map Markers** |
| 3 | SkyHUD | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/463) | Default |
| 4 | Nordic...ish TrueHUD Preset | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/63212) | Default |
| 5 | Inventory Interface Information Injector | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/85702) | Default |
| 6 | Inventory Interface Information Injector 1.5 | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/87002) | Default |
| 7 | QuickLoot IE | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/120075) | Default |
| 8 | NORDIC UI - QuickLoot IE 3.3 Patch | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/140908) | Must be below QuickLoot IE |
| 9 | moreHUD SE | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/12688) | Download **Pre AE** version |
| 10 | moreHUD Inventory Edition | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/18619) | Default |
| 11 | Patreons Menu | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/120505) | Default |
| 12 | dMenu | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/97221) | Default |
| 13 | Detection Meter | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/63057) | Default |
| 14 | Detection Meter - AE Support | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/77350) | Default |
| 15 | Show Player In Menus | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/81291) | Default |
| 16 | ImGui Icons | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/114790) | Default |
| 17 | Floating Subtitles | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/154424) | Default |
| 18 | Smart Talk | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/161500) | Download **MCM** version |

#### ⚠️ Critical: SkyHUD Config Fix
After installing Nordic UI you must manually place a config file or you will get an *"Incompatible SkyHUD config"* error on every launch.

1. Download the **Nordic UI zip** manually from [here](https://www.nexusmods.com/skyrimspecialedition/mods/49881)
2. Open the zip — navigate to: `Nordic UI - Interface Overhaul/SkyHUDPreset/Data/interface/skyhud/`
3. Extract `skyhud.txt` to your desktop
4. In MO2: right-click an empty area in the left panel → **Create empty mod** → name it `Nordic UI - SkyHUD Config Fix`
5. Double-click the new mod → **Open Mod in Explorer**
6. Create folders: `interface/skyhud/`
7. Place `skyhud.txt` inside that folder
8. Enable the mod in MO2 and place it directly below **SkyHUD** in the left panel

### Step 4 — Install Gameplay Mods

| # | Mod | Link | Notes |
|---|-----|------|-------|
| 1 | Ordinator - Perks of Skyrim | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/1137) | Default |
| 2 | Precision - Accurate Melee Collisions | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/72347) | Default |
| 3 | NPCs Take Cover | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/111890) | Default |
| 4 | True Directional Movement | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/51614) | Default |
| 5 | Death Drop Overhaul | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/151590) | Default |
| 6 | Simple Beheading - NG | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/117172) | Default |
| 7 | Next-Gen Decapitations | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/135254) | Default |
| 8 | Dynamic Collision Adjustment | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/76783) | Default |
| 9 | Floating Damage | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/14332) | Download **1.5.97** version |
| 10 | NPCs Learn to Aim | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/117908) | Default |
| 11 | Archery Locational Damage | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/63863) | Default |
| 12 | Craftable Crossbows and Bolts | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/4031) | Default |
| 13 | Experience | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/17751) | Default |
| 14 | Dragons (Actually) Fall Down | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/156824) | Default |
| 15 | Inertia (Floating Gear Fix) | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/148746) | Default |

### Step 5 — Install Animation Mods

| # | Mod | Link | Notes |
|---|-----|------|-------|
| 1 | KG Animations - Two-handers | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/101541) | Default |
| 2 | Vanargand Animations - Archery | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/60323) | Default |
| 3 | Vanargand Animations - Sneak Archery | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/56788) | Default |
| 4 | Crosshair-aligned Crossbow | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/42267) | Default |
| 5 | Comprehensive First Person Animation Overhaul | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/87169) | Default |

#### ⚠️ Run Nemesis After All Animation Mods
1. In MO2's executable dropdown, select **Nemesis**
2. Click **Update Engine**
3. Check boxes for all animation mods listed above
4. Click **Launch Nemesis Behavior Engine**
5. Wait for completion before launching the game

### Step 6 — Install Camera

| Mod | Link | Notes |
|-----|------|-------|
| SmoothCam | [Download](https://www.nexusmods.com/skyrimspecialedition/mods/41252) | In the FOMOD, select **SSE / Pre-629 (1.5.97 / Pre-AE)** — NOT the AE version |

---

## Verifying Your Install

After installing everything, check these conflicts in MO2 by double-clicking each mod → Conflicts tab:

| Mod | Should show as Winning |
|-----|----------------------|
| Nordic...ish | TrueHUD_Assets0.swf, TrueHUD_Assets1.swf |
| NORDIC UI - QuickLoot IE 3.3 Patch | LootMenu.swf |
| NORDIC UI - Interface Overhaul | hudmenu.swf, compassmarkerart.swf |
| Nordic UI - SkyHUD Config Fix | skyhud.txt |

---

## Launching the Game

Always launch through **SKSE** in MO2's executable dropdown. Never launch through Steam directly or mods will not load.

---

## Troubleshooting

**"Incompatible SkyHUD config detected"**
→ You missed the SkyHUD Config Fix in Step 3. Follow those instructions carefully.

**SmoothCam error popup on launch (mentions `versionlib-1-5-97-0.bin`)**
→ You selected the wrong FOMOD option. Reinstall SmoothCam and choose **SSE / Pre-629 (1.5.97 / Pre-AE)**.

**Game crashes when loading saves after combat**
→ Make sure you replaced the bundled HDT-SMP with Faster HDT-SMP v3.0.4 in Step 2.

**QuickLoot not appearing**
→ Confirm `QuickLootIE.esp` is checked in MO2's Plugins tab (right panel).

**Double health bars / broken HUD**
→ Nordic...ish is losing its conflict. In MO2 left panel, make sure TrueHUD is above Nordic...ish.

---

## Credits

| Credit | For |
|--------|-----|
| **Zyphhus** | CustomEldergleam add-on guide (this list) |
| **CaptPandaYT** | ElderGleam Next-Gen Visuals — all visual content |
| **outobugi** | NORDIC UI |
| **Ershin** | TrueHUD, True Directional Movement |
| **MissCorruption** | QuickLoot IE |
| **EnaiSiaion** | Ordinator |
| **All mod authors** | Every mod listed in this guide |

> This add-on list contains no mod files. All mods are downloaded directly from Nexus Mods by the user. All rights belong to their respective authors. This project is not affiliated with or endorsed by the ElderGleam team or Bethesda.

---

## Changelog

See **[CHANGELOG.md](CHANGELOG.md)** for full version history.

### 1.0.0
- Initial release
- Nordic UI full suite with TrueHUD Nordic preset
- QuickLoot IE with Nordic UI skin
- Ordinator, Precision, True Directional Movement
- SmoothCam, Experience, combat animation overhauls
- HDT-SMP v3.0.4 crash fix
