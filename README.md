<h1 align="center">Orchestral Tools Sineplayer - Windows Sample Streaming Engine on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3178c6?style=flat" alt="Release 2026"></p>

<p align="center"><i>Orchestral Tools Sineplayer - Windows sampler, sample library streaming, articulation control, offline licensing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Orchestral Tools Sineplayer on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Download Button</h2>

<p align="center">
  <a href="https://adriana-rivera.github.io/orchestral-tools-sineplayer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-articulation round-robin reset to the Articulation Settings panel, so repeated notes no longer carry over the previous cycle position after a patch reload.
* Fixed a disk streaming stall that occurred when switching between libraries stored on different drives during playback.
* Improved sample preload memory handling, reducing resident RAM by roughly 18 percent on large multi-microphone libraries at the default buffer size.
* Added an offline license re-activation option under License > Manage Offline Activation for machines without a persistent network connection.
* Removed the legacy 32-bit VST2 wrapper; only the 64-bit VST3 and standalone builds are installed now.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Per-articulation RR reset, streaming stall fix, lower RAM |
| 2026.1 | 2026-01-14 | Offline activation menu, VST3 sidechain fix, UI scaling |
| 2025.6 | 2025-11-19 | Microphone merge presets, faster library scan, crash fix |
| 2025.5 | 2025-09-30 | Keyswitch editor redesign, CC mapping backup, buffer fix |
| 2025.4 | 2025-08-07 | Articulation delay compensation, license refresh, installer cleanup |

## Core features

* Streams large sample libraries from disk with adjustable preload buffer and voice limits per instrument.
* Per-articulation control of volume, pan, tuning, delay, and round-robin behavior from the Articulation Settings panel.
* Offline licensing that stores activation state locally, so libraries load without an active internet connection.
* Keyswitch and MIDI CC mapping editor with import and export of mapping presets as files.
* Multi-microphone mixing with individual microphone position levels, width, and merge presets.
* Standalone and VST3 operation with shared settings between both, including sample path and buffer configuration.
* Library browser with search, tag filtering, and automatic detection of installed content folders.
* Articulation delay compensation aligned to host tempo and buffer size.

## Migration from previous versions

Version 2026.2 drops the 32-bit VST2 wrapper and moves configuration data from the per-user AppData folder to Documents\Orchestral Tools\Sineplayer\Config. Any custom keyswitch mappings, CC assignments, and buffer settings saved in the old location are not read automatically. Library content folders themselves are unchanged and do not need to be reinstalled.

To upgrade, back up the old AppData configuration folder before installing, then run the 2026.2 installer and use Import Presets under the Keyswitch editor to bring mappings in from the exported files. Re-apply buffer and preload values in Preferences > Audio if they differ from defaults, and confirm each library path in the Library Browser after first launch.

## FAQ
​
### Can Sineplayer run fully offline after activation?

Yes. Offline activation stores a license token on the local machine, and libraries load and play without a network connection. Reactivation is only needed after a hardware change or a license refresh.

### What happens to my keyswitch mappings after updating?

Mappings are stored as preset files and survive the update if you export them first. The 2026.2 config path change means older automatic mappings are not picked up, so import your exported preset from the Keyswitch editor.

### Does the VST3 build share settings with the standalone app?

Both read the same configuration folder and sample paths. Changes to buffer size or library locations made in one are visible in the other after a restart.

### Can I move sample libraries to another drive without reinstalling?
​
Yes. Move the content folder, then point to the new location from the Library Browser. Sineplayer re-scans the folder and keeps existing articulation and microphone settings.

## Notes

Orchestral Tools and Sineplayer are trademarks of Orchestral Tools. Windows is a trademark of Microsoft Corporation. Library content and licensing terms are set by Orchestral Tools and individual library vendors.

<!-- m:b9645b2f96 -->
