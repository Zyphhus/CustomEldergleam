# CustomEldergleam — Add-On Technical Guide

A condensed technical reference for CustomEldergleam. This complements the
[README](../README.md) install walkthrough by putting the load order, the
required manual fixes, and the conflict-resolution rules in one place.

- **List:** CustomEldergleam v1.0.0
- **Author:** Zyphhus
- **Runtime:** Skyrim SE **1.5.97** (downgraded) — *not* the 1.6.x AE executable
- **Ownership:** You must **own the Anniversary Edition upgrade** for the
  Creation Club content; the game still runs on the 1.5.97 runtime
- **Base list:** [ElderGleam Next-Gen Visuals v4.0](https://github.com/CaptPandaYT/Eldergleam-NG) by CaptPandaYT

> CustomEldergleam is **not** a standalone Wabbajack list. Install ElderGleam
> via Wabbajack first, then apply this guide on top of it manually in MO2.
>
> **Own AE, run 1.5.97.** Every version-specific pick below (SmoothCam
> Pre-629, moreHUD Pre AE, Floating Damage 1.5.97, the I3DI 1.5 backport) is
> correct *because* the runtime is the downgraded 1.5.97 executable, even
> though you own the Anniversary Edition content. Do not substitute AE builds.

---

## Known Manual Fixes Required

### Fix 1 — SkyHUD Config
- **Issue:** Nordic UI does not bundle `skyhud.txt` properly in its FOMOD.
- **Fix:** Create a separate empty mod in MO2 named `Nordic UI - SkyHUD Config Fix`.
- **Source file:** extract from the Nordic UI zip at
  `Nordic UI - Interface Overhaul/SkyHUDPreset/Data/interface/skyhud/skyhud.txt`
- **Install path in the new mod:** `interface/skyhud/skyhud.txt`
- **Load order:** directly below **SkyHUD** in the MO2 left panel.
- **Symptom if skipped:** *"Incompatible SkyHUD config detected"* error on every launch.

### Fix 2 — SmoothCam FOMOD
- **Issue:** SmoothCam 1.7 defaults to the AE build, which fails on 1.5.97.
- **Fix:** In the FOMOD installer, manually select the **SSE / Pre-629** option.
- **Symptom if wrong:** Error popup on launch referencing `versionlib-1-5-97-0.bin`.

### Fix 3 — HDT-SMP Version
- **Issue:** ElderGleam ships an older HDT-SMP that crashes on save load after combat.
- **Fix:** Disable the bundled HDT-SMP, then install
  [Faster HDT-SMP v3.0.4](https://www.nexusmods.com/skyrimspecialedition/mods/57339)
  in the same load-order position.

---

## Full Load Order (MO2 Left Panel)

Install in this order; each mod sits **below** the previous one.

### UI & HUD
| # | Mod | Nexus | Notes |
|---|-----|-------|-------|
| 1 | TrueHUD - HUD Additions | [62775](https://www.nexusmods.com/skyrimspecialedition/mods/62775) | Default |
| 2 | NORDIC UI - Interface Overhaul | [49881](https://www.nexusmods.com/skyrimspecialedition/mods/49881) | FOMOD: check HUD (SkyHUD) + Map Markers |
| 3 | SkyHUD | [463](https://www.nexusmods.com/skyrimspecialedition/mods/463) | Default |
| 4 | Nordic UI - SkyHUD Config Fix | — | Manual empty mod (see Fix 1) |
| 5 | Nordic...ish - TrueHUD preset | [63212](https://www.nexusmods.com/skyrimspecialedition/mods/63212) | Default |
| 6 | Inventory Interface Information Injector | [85702](https://www.nexusmods.com/skyrimspecialedition/mods/85702) | Default |
| 7 | Inventory Interface Information Injector for 1.5 | [87002](https://www.nexusmods.com/skyrimspecialedition/mods/87002) | Default |
| 8 | QuickLoot IE - A QuickLoot EE Fork | [120075](https://www.nexusmods.com/skyrimspecialedition/mods/120075) | Default |
| 9 | NORDIC UI - QuickLoot IE 3.3 Patch | [140908](https://www.nexusmods.com/skyrimspecialedition/mods/140908) | Below QuickLoot IE |
| 10 | moreHUD SE | [12688](https://www.nexusmods.com/skyrimspecialedition/mods/12688) | Pre AE version |
| 11 | moreHUD Inventory Edition | [18619](https://www.nexusmods.com/skyrimspecialedition/mods/18619) | Default |
| 12 | Patreons Menu | [120505](https://www.nexusmods.com/skyrimspecialedition/mods/120505) | Default |
| 13 | dMenu | [97221](https://www.nexusmods.com/skyrimspecialedition/mods/97221) | Default |
| 14 | Detection Meter | [63057](https://www.nexusmods.com/skyrimspecialedition/mods/63057) | Default |
| 15 | Detection Meter - AE Support | [77350](https://www.nexusmods.com/skyrimspecialedition/mods/77350) | Default |
| 16 | Show Player In Menus | [81291](https://www.nexusmods.com/skyrimspecialedition/mods/81291) | Default |
| 17 | ImGui Icons | [114790](https://www.nexusmods.com/skyrimspecialedition/mods/114790) | Default |
| 18 | Floating Subtitles | [154424](https://www.nexusmods.com/skyrimspecialedition/mods/154424) | Default |
| 19 | Smart Talk | [161500](https://www.nexusmods.com/skyrimspecialedition/mods/161500) | MCM version |

### Gameplay
| # | Mod | Nexus | Notes |
|---|-----|-------|-------|
| 20 | Ordinator - Perks of Skyrim | [1137](https://www.nexusmods.com/skyrimspecialedition/mods/1137) | Default |
| 21 | Precision - Accurate Melee Collisions | [72347](https://www.nexusmods.com/skyrimspecialedition/mods/72347) | Default |
| 22 | NPCs Take Cover | [111890](https://www.nexusmods.com/skyrimspecialedition/mods/111890) | Default |
| 23 | True Directional Movement | [51614](https://www.nexusmods.com/skyrimspecialedition/mods/51614) | Default |
| 24 | Death Drop Overhaul | [151590](https://www.nexusmods.com/skyrimspecialedition/mods/151590) | Default |
| 25 | Simple Beheading - NG | [117172](https://www.nexusmods.com/skyrimspecialedition/mods/117172) | Default |
| 26 | Next-Gen Decapitations | [135254](https://www.nexusmods.com/skyrimspecialedition/mods/135254) | Default |
| 27 | Dynamic Collision Adjustment | [76783](https://www.nexusmods.com/skyrimspecialedition/mods/76783) | Default |
| 28 | Floating Damage | [14332](https://www.nexusmods.com/skyrimspecialedition/mods/14332) | 1.5.97 version |
| 29 | NPCs Learn to Aim | [117908](https://www.nexusmods.com/skyrimspecialedition/mods/117908) | Default |
| 30 | Archery Locational Damage | [63863](https://www.nexusmods.com/skyrimspecialedition/mods/63863) | Default |
| 31 | Craftable Crossbows and Bolts | [4031](https://www.nexusmods.com/skyrimspecialedition/mods/4031) | Default |
| 32 | Experience | [17751](https://www.nexusmods.com/skyrimspecialedition/mods/17751) | Default |
| 33 | Dragons (Actually) Fall Down | [156824](https://www.nexusmods.com/skyrimspecialedition/mods/156824) | Default |
| 34 | Inertia (Floating Gear Fix) | [148746](https://www.nexusmods.com/skyrimspecialedition/mods/148746) | Default |

### Animations
| # | Mod | Nexus | Notes |
|---|-----|-------|-------|
| 35 | KG Animations - Two-handers | [101541](https://www.nexusmods.com/skyrimspecialedition/mods/101541) | Default |
| 36 | Vanargand Animations - Archery | [60323](https://www.nexusmods.com/skyrimspecialedition/mods/60323) | Default |
| 37 | Vanargand Animations - Sneak Archery | [56788](https://www.nexusmods.com/skyrimspecialedition/mods/56788) | Default |
| 38 | Crosshair-aligned Crossbow | [42267](https://www.nexusmods.com/skyrimspecialedition/mods/42267) | Default |
| 39 | Comprehensive First Person Animation Overhaul | [87169](https://www.nexusmods.com/skyrimspecialedition/mods/87169) | Default |

> After all animation mods are installed, run **Nemesis** (Update Engine →
> tick every animation mod above → Launch Nemesis Behavior Engine) before
> launching the game.

### Camera
| # | Mod | Nexus | Notes |
|---|-----|-------|-------|
| 40 | SmoothCam | [41252](https://www.nexusmods.com/skyrimspecialedition/mods/41252) | FOMOD: select SSE / Pre-629 (see Fix 2) |

### Physics
| # | Mod | Nexus | Notes |
|---|-----|-------|-------|
| 41 | Faster HDT-SMP v3.0.4 | [57339](https://www.nexusmods.com/skyrimspecialedition/mods/57339) | Replaces bundled HDT-SMP (see Fix 3) |

---

## MO2 Conflict Rules (verify after install)

Double-click each mod → **Conflicts** tab and confirm it wins the listed files.

| Mod | Must Win |
|-----|----------|
| Nordic...ish | `TrueHUD_Assets0.swf`, `TrueHUD_Assets1.swf` |
| NORDIC UI - QuickLoot IE 3.3 Patch | `LootMenu.swf` |
| NORDIC UI - Interface Overhaul | `hudmenu.swf`, `compassmarkerart.swf` |
| Nordic UI - SkyHUD Config Fix | `skyhud.txt` |

---

## Launch & Sanity Checks

- Always launch via **SKSE** from the MO2 executable dropdown — never through Steam.
- `QuickLootIE.esp` must be ticked in the MO2 Plugins tab.
- If you see double health bars, ensure **TrueHUD** is above **Nordic...ish**.
- This guide ships no mod files; everything is downloaded from Nexus by the user.
  All rights belong to their respective authors.
