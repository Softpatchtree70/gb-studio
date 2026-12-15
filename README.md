<h1 align="center">Gb Studio - Retro Game Boy RPG Creator for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ff8c00?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Gb Studio - Game Boy game maker, visual scripting, retro RPG editor, ROM exporter</i></p>

<p align="center"><img src="./assets/cover.png" alt="Gb Studio on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Click to Install</h2>

<p align="center">
  <a href="https://softpatchtree70.github.io/gb-studio/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a tilemap collision overlay that highlights walkable and blocked cells directly in the Scene editor.
* Fixed an exporter bug where custom font PNGs with indexed palettes produced garbled glyphs in the generated .gb ROM.
* Improved ROM build times by roughly 20 percent on projects with more than 200 scenes through incremental asset caching.
* Removed the legacy .gbsproj importer, so projects authored before version 2024.1 must be migrated first.
* Updated the bundled GBDK toolchain to the latest stable release for better C compilation warnings.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | Collision overlay, faster builds, font exporter fix |
| 2025.4 | 2025-11-03 | Actor animation preview, palette editor undo, script search |
| 2025.3 | 2025-08-21 | Sound effect mixer, plugin API refresh, memory viewer |
| 2025.2 | 2025-05-09 | Dialogue speed settings, scene duplication, ROM size report |
| 2025.1 | 2025-02-12 | New project wizard, autosave recovery, tile sheet import |

## Core features

* Build 2D top-down adventure games with scene-based tilemap editing and event placement.
* Assemble game logic with visual scripts made of triggers, conditions, and actor actions.
* Export finished projects as playable .gb and .gbc ROMs, or as web builds for embedded playback.
* Edit tiles, sprites, and palettes in the built-in pixel editor with auto-tiling support.
* Manage characters, dialogue trees, and inventory items from dedicated project tabs.
* Run projects instantly in an integrated emulator without leaving the editor window.
* Extend the editor with plugins written in JavaScript against the documented plugin API.

## Migration from previous versions

Version 2026.2 drops the legacy .gbsproj format entirely and moves user settings out of the install folder into `%APPDATA%\GbStudio`. Any project created with the 2024.1 format or earlier must be opened in 2025.x and re-saved once before it loads here, and custom themes pinned to the old folder need to be copied across manually.

Upgrade in place by installing 2026.2 over your existing copy and keeping your old install directory until the first successful build. Back up your project folders and copy your `settings.json` from the old install path into `%APPDATA%\GbStudio` before launching, then confirm each project opens and compiles once.

## FAQ

### Do exported ROMs run on original Game Boy hardware?

Yes. Builds targeting the .gb format run on cartridge hardware, flash carts, and cycle-accurate emulators. The .gbc target produces color ROMs that require a Game Boy Color or compatible flash cartridge.

### Why did my project fail to open after updating?
​
Projects saved with the pre-2024.1 .gbsproj format are no longer supported directly. Open the project once in a 2025.x release, save it, then return to 2026.2 and it will load normally.

### Can I script one game across multiple scenes?

Yes. Project-wide scripts live under the Project tab and run on scene start or custom triggers. Shared variables and actor prefabs are available to every scene without duplication.

### Are plugin scripts allowed to modify the exported ROM?

Plugins can hook build events and patch output files after compilation. Anything a plugin writes is your responsibility, and plugin failures are logged to the build console under the Output panel.

## Notes

Gb Studio is an independent project and is not affiliated with or endorsed by Nintendo. Game Boy and Game Boy Color are trademarks of Nintendo. ROM builds produced with this software are for personal and educational use.

<!-- m:0444130304 -->

