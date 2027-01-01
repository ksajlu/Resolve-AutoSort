# Resolve AutoSort (`v6.1`)

Automated media organizer for **DaVinci Resolve** projects (`.drp`, `.otio`, `.xml`, `.fcpxml`) by **Ksajlu** (`@ksajlu.avi`).

Resolve AutoSort scans your project files without needing to open DaVinci Resolve, detects referenced media assets, image sequences, and project fonts, flags pre-transfer risks, verifies files with **BLAKE2b**, and copies or moves everything into a clean folder structure-optionally packing the result into a `.ZIP` archive and generating reports.

<p align="center">
 <img width="746" height="853" alt="Resolve_AutoSort_v6 1_showcase" src="https://github.com/user-attachments/assets/805c6722-a085-41fe-bdf2-39c850427527" />
</p>

---

## Key Features

* **Project Parsing**: Supports `.drp` (database & XML), `.otio`, `.xml`, and `.fcpxml` with an optimized fast scanning engine, including an option to scan **timeline clips only**.
* **Automatic Categorization**: Sorts media into **Footage**, **Voiceover**, **Music**, **SFX**, **Graphics**, and **Other**, with customizable keyword rules in Settings and instant dropdown category overrides in the preview table.
* **Image Sequence Handling**: Detects numbered image sequences and organizes frames into dedicated sequence subfolders.
* **Font Detection**: Detects used font names directly from `.drp` projects (previewable via the **Fonts** button and automatically included in reports and exports).
* **Pre-Flight Risk Checker**: Flags volatile source folders (`Downloads`, `Desktop`, `Temp`, `Recycle Bin`), filename collisions, and destination paths close to the Windows 260-character limit before transfer.
* **Dry Run Simulation**: Checks write permissions, disk space, planned folder structure, collisions, offline files, and fonts without writing any files.
* **Copy & Move Modes**: Copy safely with Smart-Sync and collision subfolders (preserving original filenames), or use confirmed **Move Mode** with automatic rollback on cancellation, custom worker thread count, and **BLAKE2b** checksum verification.
* **Offline Media Detection & Relinking**: Highlights missing files, generates `missing_files.txt`, and lets you search a folder to relink offline assets.
* **Export & Reports**: Exports asset lists (`.csv`, `.json`, `.txt`), automatically writes `raport.txt` inside the output folder (project title, mode, transfer time, detected fonts, and full copied/moved file list), and optionally zips the sorted output.
* **Modern Dark UI**: Edge WebView2 interface with customizable accent color picker (default `#330066`), full-window drag & drop, live search (`Ctrl+F`), sortable columns, `Storage breakdown` legend, live transfer speed, Pause/Resume, optional completion chime, operation history, and lifetime stats.

---

## Download & Installation

1. Download **`AutoSort_v6.1_Setup.exe`** from the **Releases** section.
2. Run the installer and follow the setup wizard (automatically installs bundled UI fonts and offers an optional desktop shortcut).
3. Launch **Resolve AutoSort**, drag & drop your project file (`.drp` / `.otio` / `.xml` / `.fcpxml`), choose a destination folder, adjust options, and click **Sort & Copy** (or **Sort & Move**).

> **Note (Windows SmartScreen):** Because the installer is not yet code-signed, Windows may show a *"Windows protected your PC"* warning on first launch. Click **More info → Run anyway**.

---

## License & Usage

Copyright © 2027 **Ksajlu** (`@ksajlu.avi`). All rights reserved.

Resolve AutoSort is free for personal and commercial use. Unauthorized redistribution, re-uploading, resale (including bundling in paid packs), reverse engineering, or decompilation without the author's explicit permission is strictly prohibited.

---

## Links

* Website: [ksajlu.com](https://ksajlu.com)
* Instagram: [@ksajlu.avi](https://instagram.com/ksajlu.avi)
