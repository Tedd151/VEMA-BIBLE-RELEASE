# Vema — Modern Desktop Bible Study

[![Download Latest Release](https://img.shields.io/badge/Download-Latest%20Release-E0B86A?style=for-the-badge&logo=github&logoColor=E0B86A&labelColor=1B1E24)](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Linux%20%E2%80%A2%20Windows%20%26%20macOS%20Coming%20Soon-5AB8C9?style=for-the-badge&labelColor=1B1E24)
![Storage](https://img.shields.io/badge/Offline--First-SQLite%20%2B%20FTS5-4CAF7D?style=for-the-badge&labelColor=1B1E24)
![Themes](https://img.shields.io/badge/Themes-4%20Built--In%20%2B%20Custom-C696FC?style=for-the-badge&labelColor=1B1E24)

**Vema** is a fast, offline-first desktop Bible study workspace built for deep scripture reading, original-language word study, and visual verse mapping. Designed with a distraction-free, keyboard-driven interface, Vema keeps your translations, lexicons, cross-references, notes, and verse connections organized in one cohesive environment.

> [!TIP]
> **Built for Speed & Focus:** Everything runs locally out of the box with zero internet required—complete with keyboard shortcuts (`Ctrl+K`, `Ctrl+T`, `Ctrl+R`), drag-and-dock panels, and optional cross-device cloud sync.

---

## 📥 Download & Installation

Grab the latest desktop build from the **[Releases Page](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/latest)**:

| Operating System | Status | Package Format |
| :--- | :--- | :--- |
| **Linux** | ![Available](https://img.shields.io/badge/Available-Now-4CAF7D?style=flat-square&labelColor=1B1E24) | `.AppImage` / `.deb` |
| **Windows** | ![Coming Soon](https://img.shields.io/badge/Status-Coming%20Soon-D9A441?style=flat-square&labelColor=1B1E24) | `.exe` / `.msi` |
| **macOS** | ![Coming Soon](https://img.shields.io/badge/Status-Coming%20Soon-D9A441?style=flat-square&labelColor=1B1E24) | `.dmg` |

### Quick Linux Setup
* **AppImage:** Make the file executable (`chmod +x Vema-*.AppImage`) and run it directly—no installation required.
* **Debian / Ubuntu (`.deb`):** Install via `sudo apt install ./Vema-*.deb` or double-click the package in your file manager.

---

## ✨ Core Features

### 🟡 Multi-Translation Scripture Reader
![Read](https://img.shields.io/badge/Mode-Read-E0AA3C?style=flat-square&labelColor=1B1E24)
![Split](https://img.shields.io/badge/Mode-Split-5AB478?style=flat-square&labelColor=1B1E24)
![Parallel](https://img.shields.io/badge/Mode-Parallel-5A8CE6?style=flat-square&labelColor=1B1E24)
![Compare](https://img.shields.io/badge/Mode-Compare-E66482?style=flat-square&labelColor=1B1E24)

- **Four Reading Modes:** Switch seamlessly between **Read**, **Split** (two passages side by side), **Parallel** (two translations scrolling in sync), and **Compare** (verse-by-verse comparison with optional difference highlighting).
- **Bundled & Downloadable Modules:** Ships with the **KJV** ready offline, plus downloadable modules including **KJV+** (with inline Strong's tags), **Young's Literal Translation (YLT)**, **Webster Bible (1833)**, and **Swahili Toleo Wazi Neno**.
- **Fast Navigation & Copy:** Quick-bar translation pinning, `Ctrl+T` Translation Finder, `Ctrl+R` Reading History Switcher, multi-verse selection, and one-click **Copy with Reference**.

### 🔵 Original-Language Lexicons & Strong's Concordance
![Strong's](https://img.shields.io/badge/Lexicon-Strong's-5A8CE6?style=flat-square&labelColor=1B1E24)
![Thayer's](https://img.shields.io/badge/Greek-Thayer's%20%26%20Mounce-5AB8C9?style=flat-square&labelColor=1B1E24)
![BDB](https://img.shields.io/badge/Hebrew-BDB-7BA7F0?style=flat-square&labelColor=1B1E24)
![Hitchcock](https://img.shields.io/badge/Names-Hitchcock's-C696FC?style=flat-square&labelColor=1B1E24)

- **Switchable Dictionaries:** Click any tagged word in KJV+ or search directly across **Strong's Greek & Hebrew**, **Thayer's Greek Lexicon**, **Brown-Driver-Briggs (BDB)**, **Mounce Concise Greek-English Dictionary**, and **Hitchcock's Bible Names**.
- **Built-In Concordance:** Inspect every occurrence of a Strong's number with ranked English renderings, occurrence counts, percentages, and canonical book groupings.

### 🟢 Vote-Ranked Cross-References
![Cross-Refs](https://img.shields.io/badge/OpenBible.info-344%2C000%2B%20Cross--References-4CAF7D?style=flat-square&labelColor=1B1E24)

- Explore over **344,000 cross-references** powered by OpenBible.info, complete with verse previews, Old/New Testament filtering, minimum-vote thresholds, and one-click opening in your active or split pane.

### 🔴 Ropes — Visual & Sequential Verse Mapping
![Sequence Ropes](https://img.shields.io/badge/Sequence-1%20%E2%86%92%20N%20Study%20Paths-E0AA3C?style=flat-square&labelColor=1B1E24)
![Network Ropes](https://img.shields.io/badge/Network-Visual%20Node%20Canvas-E66482?style=flat-square&labelColor=1B1E24)

- **Sequence Ropes:** Build ordered `1 → N` study paths and step through passages using `n` / `p` keyboard shortcuts with live progress tracking.
- **Network Ropes:** Map theological themes on an Obsidian-style infinite canvas with draggable verse cards, custom-labeled directional arrows, color-coded group boxes, and a guided **Walk the Path** mode.

### 🟠 Notes & Word-Level Highlights
![Slot 1](https://img.shields.io/badge/Highlight-Gold-E0AA3C?style=flat-square&labelColor=1B1E24)
![Slot 2](https://img.shields.io/badge/Highlight-Emerald-5AB478?style=flat-square&labelColor=1B1E24)
![Slot 3](https://img.shields.io/badge/Highlight-Cobalt-5A8CE6?style=flat-square&labelColor=1B1E24)
![Slot 4](https://img.shields.io/badge/Highlight-Rose-E66482?style=flat-square&labelColor=1B1E24)

- **Precision Highlighting:** Highlight individual words or full verses using four theme-adaptive color slots, plus highlight key passages inside lexicon entries.
- **Verse & Chapter Notes:** Write markdown-friendly notes anchored to specific verses or entire chapters (`Ctrl+S` to save), browse everything in canonical Bible order, and export to **Markdown**, **JSON**, or `.vema` backups.

### 🟣 Instant Full-Text Search & Command Palette
- **SQLite FTS5 Search:** Search across Bibles and dictionaries with automatic Greek accent and Hebrew vowel-point normalization, smart reference parsing (`jn 3:16`, `1 cor 13:4-7`), and direct Strong's token lookups (`G4151`).
- **Command Palette (`Ctrl+K`):** Jump to any passage, word, Strong's number, or workspace screen without lifting your hands from the keyboard.

---

## 🎨 Customizable Workspace & Themes

Rearrange, split, tab, and save custom drag-and-dock layouts tailored to reading, word study, or verse mapping—or create your own palette with built-in WCAG contrast verification.

| Theme | Palette Swatch | Look & Feel |
| :--- | :--- | :--- |
| **Dark** *(Default)* | ![Dark](https://img.shields.io/badge/Dark-Warm%20Gold-E0B86A?style=flat-square&labelColor=14161A)
