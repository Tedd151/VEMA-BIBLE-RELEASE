<img width="1873" height="1067" alt="Pasted image" src="https://github.com/user-attachments/assets/e3eb9a47-6afb-4d41-8239-9b779ffc11bd" />
<img width="1871" height="1069" alt="Pasted image (4)" src="https://github.com/user-attachments/assets/ce2f5f03-fd10-408e-a7fb-f9dfa9368d40" />
<img width="1877" height="1071" alt="Pasted image (2)" src="https://github.com/user-attachments/assets/7964e496-7bd1-4e42-94d3-187665360a48" />


# 📖 Vema Bible `v1.0.0`

**An offline-first, distraction-free Bible study desktop workspace.**

*Formerly known as Memra* · Built with Flutter, Dart & SQLite FTS5

## 🧭 Table of Contents

* [📥 Downloads & Quick Install](#-downloads--quick-install)

* [✨ Key Features](#-key-features)

* [⌨️ Keyboard Shortcuts](#️-keyboard-shortcuts)

* [🚀 What's New in `v1.0.0`](#-whats-new-in-v100)

* [💜 Supporter Perks](#-supporter-perks)

* [📜 Attribution & Data Notice](#-attribution--data-notice)

* [💬 Feedback & Contact](#-feedback--contact)

## 📥 Downloads & Quick Install

| Platform | Direct Download / Store | Status | 
| ----- | ----- | ----- | 
| 🪟 **Windows** | [**Download on Microsoft Store**](https://apps.microsoft.com/detail/9ppblxb5wzzr?ocid=webpdpshare) *(search **Vema Bible**)* |  | 
| 🐧 **Linux (`.deb`)** | [**Download `vema-1.0.0-linux-x86_64.deb`**](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/bible-software/vema-1.0.0-linux-x86_64.deb) |  | 
| 🎩 **Linux (`.rpm`)** | [**Download `vema-1.0.0-linux-x86_64.rpm`**](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/bible-software/vema-1.0.0-linux-x86_64.rpm) |  | 
| 📦 **Linux (`.AppImage`)** | [**Download `vema-1.0.0-linux-x86_64.AppImage`**](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/bible-software/vema-1.0.0-linux-x86_64.AppImage) |  | 
| 🍎 **macOS** | — |  | 
| 🤖 **Android** | — |  | 

* **Debian / Ubuntu (`.deb`):**

  ```
  sudo apt install ./vema-1.0.0-linux-x86_64.deb
  
  ```

* **Fedora / RHEL (`.rpm`):**

  ```
  sudo dnf install ./vema-1.0.0-linux-x86_64.rpm
  
  ```

* **Any Linux distro (`.AppImage`):**

  ```
  chmod +x vema-1.0.0-linux-x86_64.AppImage
  ./vema-1.0.0-linux-x86_64.AppImage
  
  ```

## ✨ Key Features

> \[!TIP\]
> **Built for deep study without distractions.** Vema ships with **KJV** ready offline, zero ads, and zero trackers.

* 🪟 **Multi-Pane Reading Modes:** Switch seamlessly between **Read**, **Split**, **Parallel**, and **Compare** (with optional word-level diff highlighting).

* 📚 **Strong's Concordance & Lexicons:** Click any tagged word in `KJV+` to inspect **Strong's**, **Thayer's**, **Brown-Driver-Briggs (BDB)**, **Mounce**, or **Hitchcock's Bible Names**, including ranked concordance renderings.

* 🔗 **Cross-References:** Vote-ranked **OpenBible.info** cross-references filterable by testament and minimum votes.

* 🕸️ **Ropes (Passage Mapping):** Build named, color-coded **Sequence** (step-by-step reading order) and **Network** (visual canvas with draggable cards and labeled arrows) verse collections.

* 📝 **Notes & Word-Level Highlights:** Write verse- or chapter-level notes, highlight individual words across four color slots, filter/sort/search your notes, and export to **Markdown**, **JSON**, or full **`.vema` backups**.

* 🔌 **Offline-First & Private:** Additional translations (`KJV+`, `Webster`, `YLT`, `Swahili Toleo Wazi Neno`), lexicons, and cross-references download inside **Settings → Modules**.

## ⌨️ Keyboard Shortcuts

| Shortcut | Action | 
| ----- | ----- | 
| Ctrl + K | Open **Command Palette** | 
| Ctrl + T | Switch translation | 
| Ctrl + R | Revisit reading history | 
| Ctrl + F | Search notes | 
| Ctrl + Z / Ctrl + Shift + Z / Ctrl + Y | Undo / Redo *(Ropes, Highlights, Notes)* | 
| Esc / Ctrl + Enter | Close / Save in New Note dialog | 

## 🚀 What's New in `v1.0.0`

* **New 3-row header & filter bar:** Switch between `All`, `Notes`, and `Highlights` with live counts, filter by color slots (`Slot 1–4`), sort (`Newest First`, `Oldest First`, `Bible Order`), toggle `List / Compact` density, and jump to search with Ctrl + F.

* **Inline word-highlight spans & chapter headers:** Cards display reading-font verse previews with inline word-highlight pills, grouped under pinned `Book · Chapter N` headers.

* **Redesigned right editor panel & slide-over:** Dedicated `380px` editor with quote preview, highlight color swatches, `Open in reader`, inline `Add to rope`, and a responsive slide-over drawer on narrower windows (`< 1100px`).

* **Quick note creation:** Added the `+ New Note` dialog with human-readable verse reference parsing and keyboard shortcuts (Esc / Ctrl + Enter).


* **Seamless mode transitions:** Switching between `Read`, `Split`, and `Parallel` modes keeps Pane 0 mounted with zero-reflow animations and smooth cross-fades.

* **Faster scrolling on long chapters:** Lightweight idle verse rendering removes lag on chapters like Psalm 119.

* **Clearer navigation & icons:** Widened navigation rail (`Bible`, `Notes`, `Ropes`, `Search`, `Support`, `Settings`), clearer toolbar labels (`Study`, `Layout`), and a two-level neutral/underline toggle system.

* **Cohesive micro-animations:** Reduced-motion-aware animations across navigation, overlays, popovers, the Bible reader, Study panel, and Ropes canvas.


* **Session Undo / Redo:** Full Ctrl + Z / Ctrl + Shift + Z / Ctrl + Y support across **Ropes** (moving cards, links, labels, conversions, deletions), **Highlights**, and **Notes**, plus a floating **Undo toast** with a countdown bar for destructive actions.

* **Windows:** Available on the [**Microsoft Store**](https://apps.microsoft.com/detail/9ppblxb5wzzr?ocid=webpdpshare) as **Vema Bible**.

* **Linux (`x86_64`):** Packaged as `.deb`, `.rpm`, and `.AppImage` builds compiled on `ubuntu-24.04`.

* **Bundled database:** Ships with KJV (`assets/db/bible.db`) offline-ready.

## 💜 Supporter Perks

> \[!NOTE\]
> Vema Bible's core study features are free to use offline. Supporters help fund development, hosting, and upcoming **macOS** and **Android** releases, and unlock:
>
> * ☁️ **Cloud Sync** across devices
>
> * 🌑 **Obsidian** & **Night Watch** built-in themes
>
> * 🎨 **Custom Theme Editor** with live WCAG contrast checks

## 📜 Attribution & Data Notice

* **Scripture & Reference Modules:** Public domain and open-licensed works (including **OpenBible.info** cross-references under **CC BY 4.0**). Full credits and license details are listed inside the app under **Settings → About**.

* **Source Code:** Vema Bible is closed-source software. This repository hosts official release binaries and installation notes only.

## 💬 Feedback & Contact

* **Bug reports & suggestions:** `vemasupport@gmail.com` *(or inside the app via Ctrl + K → Report a bug / Contact developer)*

* **Issues:** Open a ticket in this repository's **Issues** tab if you run into installation or runtime problems.

[**⬆ Back to top**](#-vema-bible-v100)
