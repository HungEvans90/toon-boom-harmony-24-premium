<h1 align="center">Toon Boom Harmony 24 Premium - 2D Animation and Rigging Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3fb950?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Toon Boom Harmony 24 Premium - 2D animation software, drawing and rigging, compositing tools, animation production</i></p>

<p align="center"><img src="./assets/cover.png" alt="Toon Boom Harmony 24 Premium on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Open Install Guide</h2>

<p align="center">
  <a href="https://hungevans90.github.io/toon-boom-harmony-24-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a non-destructive node preview in the Compositing view so FX adjustments render before you commit a write node.
* Fixed a crash in the Decomposer when importing multi-layer PSD files with clipping masks.
* Improved playback caching on the Camera view, cutting scrubbing stalls on scenes with more than 40 exposure layers.
* Removed the legacy 32-bit QuickTime export option from the File menu; MOV output now goes through the 64-bit encoder only.
* Updated the bundled Cut-out Rigging toolset to recompute bone hierarchies after a Cut-out Character Master reparent.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 24.3.2 | 2026-02-11 | Non-destructive FX preview, Decomposer PSD clipping fix, faster camera scrubbing |
| 24.3.1 | 2026-01-27 | Bone hierarchy recompute, 64-bit MOV encoder default, timeline snapping fixes |
| 24.3.0 | 2026-01-09 | New Draw-to-Rig workflow, node graph search, texture library refresh |
| 24.2.4 | 2025-12-02 | Vector pencil stability, brush presets, Dutch-language UI strings |
| 24.2.3 | 2025-11-14 | Exposure sheet export fixes, OFX plugin loading, startup time |
​
## Core features

* Draw vector and bitmap artwork in the Drawing view with pressure and tilt input from Wacom and similar tablets.
* Rig cut-out characters using the Cut-out, Deformation, and Master Controller toolsets.
* Build node-based composites with the Compositing view, mixing 2D layers, effects, and camera moves.
* Animate to a full timeline and exposure sheet, with onion skin, sound scrubbing, and pose tools.
* Render scenes through the Write node to MOV, MP4, image sequences, and layered PSD output.
* Import scanned drawings and layered PSD, AI, and EMF art through the Decomposer.
* Share scene assets across productions with the library browser and template scenes.
* Run batch rendering and background queues from the Render command with render farm export.

## Migration from previous versions

Harmony 24 stores scenes in the `.hm24` project format, and scenes saved in 23.x open in read-write mode with the rig layers preserved. Settings moved from the per-user AppData folder to a shared `Harmony\24\Settings` path, so custom toolbars, brush sets, and keyboard maps are no longer picked up from the old location. The 32-bit QuickTime export and the old Flash JSON export are no longer available, so any pipeline scripts calling those modules need an alternate output node.

Before upgrading, open the previous version and export your custom toolbars, brush sets, and keyboard maps from Preferences, then copy the old `AppData\Roaming\Toon Boom\Harmony` folder to a backup drive. Run the 24 installer from an administrator account, log in once to let it create the new settings folder, and import each saved configuration file through Preferences. Validate one production scene in 24 before removing version 23 from the workstation.

## FAQ

### Can I open scenes saved in Harmony 23 with version 24?
Yes. Version 23 scenes open in read-write mode in Harmony 24 and are re-saved with the `.hm24` extension. Once saved in 24, they will not open in 23, so keep the original copies until a production is finished.

### Where do my custom brush sets go after upgrading?
They live under the shared `Harmony\24\Settings` path instead of the per-user AppData folder. Export the old sets from Preferences in the previous version and import them into 24, or copy the folder manually and restart the application.
​
### Does Harmony 24 still support scripting for render automation?
Yes. Render and batch scripts continue to run through the Render command line, but scripts that call the retired Flash JSON export module must be rewritten to use an image sequence or MP4 write node.

### What happens to my OFX plugins after the update?
OFX plugins load from the plugin path listed in Preferences, which did not move in 24. Confirm the path on first launch and restart once if a plugin does not appear in the effect list.

## Notes

Toon Boom and Harmony are trademarks of Toon Boom Animation Inc. This page is an independent download and reference resource and is not affiliated with or endorsed by the vendor. Product versions, build numbers, and file format behavior are described as published at the date of each release.

<!-- m:7e7bd2d8ba -->

